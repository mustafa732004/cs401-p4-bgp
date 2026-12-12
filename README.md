# CS401 - P4 BGP Multi-homing - requirements 5 and 6

AS 65001 CE, AS 65100 ISP-A, AS 65200 ISP-B, AS 65300 TRANSIT. GNS3, Cisco c3725 only.

## Requirement 5: CE must never carry traffic between ISP-A and ISP-B

**Configure on CE only:**

```text
configure terminal
ip prefix-list ANNOUNCE seq 5 permit 198.51.100.0/24
router bgp 65001
 neighbor 10.1.1.2 prefix-list ANNOUNCE out
 neighbor 10.1.2.2 prefix-list ANNOUNCE out
end
```

CE learns `203.0.113.0/24` from both providers. Without an export filter, CE can advertise its best path learned from one provider to the other, making CE available as a transit path. The outbound prefix list permits only the company's exact `198.51.100.0/24`. The implicit deny blocks everything else, so no explicit deny line is needed.

**Verify on CE:**

```text
show ip bgp neighbors 10.1.1.2 advertised-routes
show ip bgp neighbors 10.1.2.2 advertised-routes
```

Each neighbor should receive one prefix: `198.51.100.0/24`. Neither should receive `203.0.113.0/24` from CE.

**Verify on both ISPs:**

```text
show ip bgp 203.0.113.0
```

The only path should be through TRANSIT: next hop `10.2.1.2` on ISP-A or `10.2.2.2` on ISP-B. There should be no path via CE (`10.1.1.1` or `10.1.2.1`, respectively).

**If you demonstrate the difference without the filter:** In this GNS3 lab, with requirement 3 still active, CE selects ISP-A for `203.0.113.0/24`. ISP-A cannot accept a path from CE containing its own AS (`65100`). ISP-B can learn a second path via CE (`10.1.2.1`). The leaked path is `65001 65100 65300` without the requirement 4 prepend. If the requirement 4 route map still matches all exports to ISP-B, extra `65001` entries will appear. Record which policies were active when taking each measurement and verify the filter is restored afterward.

## Requirement 6: Detect a silent ISP-A link failure faster than default

Take down the **SW-A to ISP-A** leg, not the **CE to SW-A** leg. Check that CE's `Fa0/0` stays up. CE does not get a local link-down event, so BGP fast external fallover cannot detect the failure that way. With no separate detection mechanism, CE waits for the negotiated BGP hold timer to expire (normally 180 seconds with the default settings on both peers).

### Option A: BFD on CE and ISP-A

**CE:**

```text
configure terminal
ip cef
interface FastEthernet0/0
 bfd interval 300 min_rx 300 multiplier 3
exit
router bgp 65001
 neighbor 10.1.1.2 fall-over bfd
end
```

**ISP-A:**

```text
configure terminal
ip cef
interface FastEthernet0/0
 bfd interval 300 min_rx 300 multiplier 3
exit
router bgp 65100
 neighbor 10.1.1.1 fall-over bfd
end
```

**Verify on CE before the test:**

```text
show bfd neighbors
show ip bgp neighbors 10.1.1.2 | include BFD
```

Confirm the BFD session is `Up` and BGP is using BFD. Three missed intervals at 300 ms give a nominal detection time of about 0.9 s if that interval is negotiated. This is not a measured failover time.

**IOS support:** Cisco lists BFD for BGP starting at 12.4(4)T in the 12.4 family. Don't assume every c3725 image supports it. Check `show bfd neighbors` before relying on it. If the session stays down even though CE can ping `10.1.1.2`, and the image supports the command, try `no bfd echo` on `Fa0/0` on both routers and recheck.

### Option B: Shorter BGP timers on CE only

Use this instead if BFD is not supported or if provider routers must remain unchanged. Requirement 4's CE-only restriction is written for inbound path selection; requirement 6 does not repeat it.

```text
configure terminal
router bgp 65001
 neighbor 10.1.1.2 timers 3 9
end
```

The BGP OPEN exchange negotiates the smaller hold time. With the ISP-A default and CE advertising 9 seconds, the session uses a 9-second hold time with 3-second keepalives. The new timers take effect when the session re-establishes. Confirm the values before measuring:

```text
show ip bgp neighbors 10.1.1.2
```

A silent failure should be detected within one hold interval of the last received BGP message. End-to-end recovery can take longer than detection.

### Measure for the results sheet

1. From PC1, start a continuous ping using the VPCS console:

   ```text
   ping 203.0.113.1 -t -i 1000
   ```

2. Once pings are stable and ISP-A is preferred, trigger the silent failure. Count consecutive lost probes until replies resume. Record the outage as an estimate based on the observed probe spacing, not as an exact protocol detection time. A one-second probe interval can miss a sub-second outage.
3. On CE, cross-check the timestamped `%BGP-5-ADJCHANGE` line against the time the link was interrupted. Restore the link and wait for ISP-A to be preferred again before repeating. Run three trials per tested configuration; record each and the average. Compare against the default-timer baseline.
