<!-- Generated from task queues by .workbench/generate_roadmap.py. Do not edit by hand. -->
# Roadmap: ha-zte-router-5g-monitor

Forward view for `ha-zte-router-5g-monitor`, and the record of what has been decided against. The integration is feature-complete for its core purpose — monitoring, SMS, data-usage tracking and a small set of safe controls. Most of what remains is either verification work on hardware nobody has tested, or write controls that have been considered and declined.

Format document `roadmap_format.md` used.

**Reviewed 2026-09-05** against the running instance (121 entities) and the current source.

---

## To Be Done

### Billing-cycle write controls

Configurable data limit number control and cycle reset day selector on the Data sub-device.

## Maybe

### Entity defaults learned from the router's answers and declarations

Disable unused entities automatically on first setup based on router model responses.

### SMS feature-group toggle

Options-flow toggle to disable SMS polling completely for SIMs with no SMS plan or users who do not want SMS entities.

## Blocked

### Encrypted SMS sending

Encrypted SEND_SMS payload handling for newer MC888/MC889 firmware.

**Reason:** : Web UI script capture from an MC888/MC889 running the encrypted SMS firmware.

### Per-band and per-network Wi-Fi detail

Granular 2.4GHz / 5GHz Wi-Fi client counts and per-SSID connected status.

**Reason:** : A second physical ZTE hardware model with multiple SSIDs enabled to verify cross-model endpoint stability.

## Parked

### "Refresh Now" always re-logs in

Force full session re-authentication on every manual Refresh Now button press.

**Reason:** : Reopens if a silent logged-out fault is confirmed on live hardware.

## Declined

### Band locking — write side

Write-side commands to lock cellular bands were declined because an unrecoverable lock severs WAN connectivity.

**Reason:** 2026-07-29: Locking the router to a band it cannot see kills WAN connection completely with no automatic router rollback, risking stranded connectivity.

### Cell locking (PCI)

Locking router to specific cellular PCI was declined due to carrier cell reallocations causing silent outages.

**Reason:** 2026-07-29: Cell locking is fragile as mobile operators dynamically shift cells with maintenance and load, causing sudden complete outages.

### DNS and static address binding

Exposing DNS and DHCP static binding controls was declined as static network infrastructure belongs in router UI.

**Reason:** 2026-07-29: DNS settings and DHCP address reservations are core infrastructure configured once at setup and do not belong in a monitoring integration.

### Projection accuracy from cycle history

Historical cycle data blending for cycle usage projections was declined due to storage complexity and cycle resets.

**Reason:** 2026-07-29: Cross-cycle usage blending adds state persistence and fallback complexity for modest early-cycle smoothing that stabilizes naturally after day three.

### Reboot-on-degradation blueprint

Providing an automated reboot blueprint was declined because README automation examples already provide tested patterns.

**Reason:** 2026-07-29: The README automation example Auto-Reboot on a Prolonged Outage fulfills the need without packaging overhead and maintenance.

### Router operating mode (OPERATION_MODE)

Exposing OPERATION_MODE switch was declined because changing LAN role/addressing breaks Home Assistant communication.

**Reason:** 2026-07-29: Changing router LAN role and addressing cuts off Home Assistant communication and removes the interface needed to undo it.

### Token persistence

Saving login token to reuse after Home Assistant restart was declined because dead tokens return normal empty responses.

**Reason:** 2026-07-29: Saving the login token across restarts risks starting with a dead token that the router reports as an empty response rather than an error, saving only one login per restart.
