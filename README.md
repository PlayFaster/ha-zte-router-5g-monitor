<!-- markdownlint-disable MD033 -->

# ZTE Router 5G Monitor for Home Assistant

[![Marketplace Integration](https://img.shields.io/badge/Marketplace-Integration-orange.svg)](https://hacs.xyz/) [![Marketplace Custom](https://img.shields.io/badge/Marketplace-Custom-41BDF5?logo=home-assistant&logoColor=white)](https://www.home-assistant.io/integrations/marketplace/#custom-repositories) [![Latest Release](https://img.shields.io/github/v/release/PlayFaster/ha-zte-router-5g-monitor?label=Release&logo=github)](https://github.com/PlayFaster/ha-zte-router-5g-monitor/releases) [![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0) [![Validate](https://github.com/PlayFaster/ha-zte-router-5g-monitor/actions/workflows/validate.yaml/badge.svg)](https://github.com/PlayFaster/ha-zte-router-5g-monitor/actions/workflows/validate.yaml) ![Coverage](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/PlayFaster/0376d580e72d0abc493665a80396f701/raw/coverage.json) [![Last Commit](https://img.shields.io/github/last-commit/PlayFaster/ha-zte-router-5g-monitor?label=Last%20commit)](https://github.com/PlayFaster/ha-zte-router-5g-monitor/commits/main)

---

![ZRM Logo](custom_components/zte_router_5g/brand/dark_logo.png)

---

A Home Assistant integration for **ZTE 5G CPE Routers** providing Signal Stats, Data Usage & SMS Management.

> [!NOTE]
>
> **Is this the right integration for you?**
>
> - **If you have a ZTE 5G/LTE Router in the MC7010, MC888 Pro, MC801, MC888, MC889, MF266, MF286 or MF289 family** and want to monitor your 5G/LTE connection quality, data usage, and manage SMS messages directly from Home Assistant, then **yes**.
> - **This integration is for you if** you want:
>   - **Advanced Signal Diagnostics** — SNR, RSRP, RSRQ and RSSI for LTE and 5G, as reported by your router, refreshed as often as every 30 seconds.
>   - **Data Usage Monitoring** — Track data usage and projected usage per month or per bill, and set alerts for high use.
>   - **SMS Management** — View the most recently received message content and send SMS messages directly in HA.
>   - **Polling Control** — Pause polling and adjust the scan interval dynamically from the HA UI or via automation.
>
> Reads and writes are verified on the **ZTE MC7010** (5G Outdoor CPE), and on the **ZTE MC888 Pro** (Indoor 5G Wi-Fi 6 CPE). This is powered by a dynamic [Device Profile system](#-device-profile) that works to automatically discover write tokens and parameter schemas across the broader ZTE `goform` family.

## 📋 Table of Contents

- [ZTE Router 5G Monitor for Home Assistant](#zte-router-5g-monitor-for-home-assistant)
  - [📋 Table of Contents](#-table-of-contents)
  - [🔧 Compatibility \& Tested Devices](#-compatibility--tested-devices)
  - [🎯 Use Cases](#-use-cases)
  - [✅ Features](#-features)
  - [🔍 What You Get](#-what-you-get)
  - [🔘 Controls \& Settings](#-controls--settings)
  - [💬 SMS Actions](#-sms-actions)
  - [🧹 Reset Entities Action](#-reset-entities-action)
  - [💡 Example Automations](#-example-automations)
  - [📥 Installation](#-installation)
  - [📋 Configuration](#-configuration)
  - [🔩 Under the Hood - Technical Architecture](#-under-the-hood---technical-architecture)
  - [❓ FAQ \& Troubleshooting](#-faq--troubleshooting)
  - [❗ Known Limitations / ❔ What's Missing?](#-known-limitations---whats-missing)
  - [❌ Removal](#-removal)
  - [📝 Maintenance Status](#-maintenance-status)
  - [🤝 Contributors \& Acknowledgements](#-contributors--acknowledgements)
  - [🔀 Other Options](#-other-options)
  - [📄 License](#-license)
  - [🧩 Other Home Assistant Projects by PlayFaster](#-other-home-assistant-projects-by-playfaster)

## 🔧 Compatibility & Tested Devices

**📟 Router Hardware:**

- **Read and Writes Confirmed On**:
  - **ZTE MC7010** (5G Outdoor CPE) — **Live Hardware Verified** on firmware `V1.0.0B01` and `V1.0.0B03`.
  - **ZTE MC888 Pro** (Indoor 5G Wi-Fi 6 CPE) — **Verified** on firmware `V1.0.1B03` / `V1.0.1B04`.
  - Confirmed in both bridge mode and router mode.

- **Expected Compatible (ZTE `goform` API Family)**:
  - Other ZTE 5G/4G CPE modems using the `goform` interface are expected to work, including:
    - **ZTE MC801 / MC801A** (Indoor 5G CPE)
    - **ZTE MC888 / MC888A / MC888 Ultra** (Indoor 5G Wi-Fi 6 CPE)
    - **ZTE MC889 / MC889A / MC889 Pro** (Outdoor 5G CPE)
    - **ZTE MF266 / MF286 / MF289** (LTE/4G Outdoor & Indoor CPEs)
  - _(Note: The dynamic [Device Profile system](#-device-profile) should automatically discover write tokens and parameter schemas across the broader ZTE `goform` family. These remain unverified on live hardware)._

- **Reading, Writing, and Support**
  - **Reading (Sensor Metrics)**: Supported broadly across the ZTE `goform` API family. The integration dynamically queries supported parameter names on startup, creating working entities even on previously unverified models.
  - **Writing (Controls & SMS)**: Write token formats and form payloads vary by firmware. The integration dynamically resolves write protocols where possible (see [Device Profile](#-device-profile)).
  - **Silent Refusals**: ZTE routers may return `200 OK` with `{"result":"success"}` for unperformed write operations. If you experience this, consider submitting a diagnostic download, see [How do I download diagnostics?](#-how-do-i-download-diagnostics).

> [!TIP] **Help verify your router model**
>
> A **Diagnostic Download** is the primary troubleshooting step for issues:
>
> - **Model Verification**: Sharing a download helps map supported parameter dictionaries for new hardware models.
> 🔒 **Privacy**: Passwords, credentials, subscriber identifiers (IMSI/ICCID), carrier names, phone numbers, and SMS messages are automatically redacted or pseudonymized before saving, whatever field they appear in.
>
> - **Duration**: Discovery may take a minute or two in the background without a progress indicator.
>
> 📖 See [How do I download diagnostics?](#-how-do-i-download-diagnostics) for step-by-step instructions.

- **Not Compatible (Incompatible Router Families)**:
  - ❌ **ZTE G5-Series Next-Gen Routers (G5TC, G5TS, G5C, G5 Max)** — These use ZTE's OpenWrt-based `/ubus/` JSON-RPC API instead of `goform`. Use **[`ha-zte-ng-router`](https://github.com/rosenrot00/ha-zte-ng-router)** instead.
  - ❌ **ZTE Landline Fiber ONTs / DSL Routers (F6640, F680, H288A, H388X, FIBRA6S/Livebox 6s, etc.)** — These use ZTE's `_type=` Lua/XML web interface and focus on LAN tracking rather than cellular metrics. Use **[`zte_tracker`](https://github.com/juacas/zte_tracker)** or **[`ha-zte-fibra`](https://github.com/AldenDana/ha-zte-fibra)** instead.
  - ❌ **Non-ZTE hardware.**

> [!NOTE]
>
> This is a 5G/LTE signal monitor, data use tracker and SMS client. It does not provide LAN/WiFi client device tracking.

**🌐 Network:**

- Local network access to the router is required. No cloud account or internet access is needed.

**🏠 Home Assistant Version:**

- Minimum: Home Assistant **2025.2**
- Minimum Python: **3.13+** (this is built into and handled by HA, but relevant for non-standard installs).

## 🎯 Use Cases

- **Signal Monitoring**: Live and historical 5G/LTE signal data enable the monitoring of router performance. See [Reading Your Signal Data](#-reading-your-signal-data)
  - **Best Signal**: Use signal diagnostics (SNR, RSRP) to optimize the physical placement or orientation of your router. → [Morning Signal Report](#-morning-signal-report) example.
  - **Performance Tracking**: Use signal history to check whether the performance from your 5G/LTE ISP is stable or changing. → [Cell Tower Change Alert](#-cell-tower-change-alert) example.
  - **Connection Quality**: Know if your router has dropped to a lower-capability 4G/LTE only connection. → [Signal Quality Alert](#-signal-quality-alert) example.

- **Data Cap Management**: Create automations to get notified when your usage crosses a threshold you set (for example, as you approach your monthly data limit) to avoid unexpected overage charges on limited 5G plans. → [Data Usage Alert](#-data-usage-alert) example.

- **Unattended Recovery**: Fail over to a backup APN, or restart the router, when the connection stops recovering on its own. → [APN Failover](#-apn-failover--network-selection) and [Auto-Reboot on a Prolonged Outage](#-auto-reboot-on-a-prolonged-outage) examples.

- **Smart SMS Gateway**: Use your router as a notification bridge; for example, forward home security alerts to your mobile phone. → [Alert on Incoming SMS](#-alert-on-incoming-sms) example.
  - ❗**Obligatory Warning**: It is _**YOUR**_ responsibility to understand whether having your Router send SMS messages is going to incur an extra charge from your ISP.

## ✅ Features

### 📡 Advanced 5G/LTE Diagnostics

Track signal strength metrics (SNR, RSRP, RSRQ, RSSI), serving cell tower details, and active carrier bands — as often as every 30 seconds. Which metrics your router reports depends on its firmware.

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

- **Detailed Signal Metrics**: SNR, RSRP, RSRQ and RSSI for the 5G NR and the LTE anchor cell tower, as far as your router reports them — firmware differs on which it fills in.
- **Cell Tower Info**: Monitor Cell ID, eNodeB ID, PCI, and active bands. See the [Cell Tower Change Alert](#-cell-tower-change-alert) example.
- **Connection Type**: Track Carrier Aggregation and ENDC status plus LTE and 5G bands in use. See the [Signal Quality Alert](#-signal-quality-alert) example.
- **Per-Carrier and Per-Antenna Detail** _(disabled by default)_: RSRP, RSRQ, SNR and RSSI for the aggregated secondary cell, RSRP for each of the two 5G receivers, and the 5G NSA and SA band locks. Confirmed on the MC7010; other models report a subset.
- **Neighbor Cells** _(disabled by default)_: How many other 4G cells your router can hear, with each one's channel, cell ID, quality (RSRQ) and strength (RSRP) as attributes. Useful when aiming an antenna or choosing a location. The MC7010 reports it; the MC888 Pro does not.

![Signal Sensors](.github/images/zte_5g_signal_sensors.png)

---

</details>

<br>

### 📶 Reading Your Signal Data

This integration reports a lot of signal numbers. This section explains which ones are useful, what to expect, and how to compare one setup (location, config) against another.

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

#### Start with two numbers

| Look at  | To answer                         | Entity                |
| :------- | :-------------------------------- | :-------------------- |
| **SNR**  | _How fast will this actually go?_ | `5G SNR`, `LTE SNR`   |
| **RSRP** | _Do I have coverage at all?_      | `5G RSRP`, `LTE RSRP` |

**SNR (Signal Quality) is the best predictor of actual speeds.** It measures your signal against what competes with it, and it tracks achievable throughput more closely than anything else the router reports.

> **SNR and SINR** are related but separate metrics. **SNR** (Signal-to-Noise Ratio) measures the signal against background noise; **SINR** (Signal-to-Interference-plus-Noise Ratio) measures it against noise _plus_ interference from other transmitters. **This integration reports SNR**, as `LTE SNR` and `5G SNR`.

**RSRP (Signal Strength) is raw received power.** It tells you whether the tower is reaching you, not how well the connection will perform.

They move independently, and provide different insight:

- **Strong RSRP, poor SNR** — you are close to a busy tower. Plenty of signal, but lots of interference. Speeds disappoint despite "full bars".
- **Weak RSRP, good SNR** — you are far out from the tower but the sector is quiet. Often perfectly usable, and sometimes faster than the first case.

![SNR vs RSRP](.github/images/zte_5g_snr_rsrp.png)

#### What the numbers mean

| Metric         | Excellent | Good       | Fair        | Poor   |
| :------------- | :-------- | :--------- | :---------- | :----- |
| **SNR** (dB)   | > 20      | 13 to 20   | 0 to 13     | < 0    |
| **RSRP** (dBm) | > −80     | −80 to −90 | −90 to −100 | < −100 |
| **RSRQ** (dB)  | > −10     | −10 to −15 | −15 to −20  | < −20  |
| **RSSI** (dBm) | > −65     | −65 to −75 | −75 to −85  | < −85  |

RSRP, RSRQ and RSSI are negative — **closer to zero is stronger**.

#### More detail, if the headline numbers are not enough

These are **disabled by default** — enable them from the device's Entities tab. Each carries an about note explaining what it shows.

Which of them your router fills in depends on its firmware. Enable the ones you want and see; an entity the router does not report simply stays empty.

| Entity | Shows |
| :-- | :-- |
| `CA Secondary Cell RSRP`, `CA Secondary Cell RSRQ`, `CA Secondary Cell SNR`, `CA Secondary Cell RSSI` | The aggregated second carrier, separately from the primary. Its SNR is often the better of the two, which the headline `LTE SNR` does not show |
| `5G RSRP Antenna 1`, `5G RSRP Antenna 2` | The two 5G receivers separately. A steady gap between them points at placement or an obstruction rather than at the network |
| `5G NSA Band Lock`, `5G SA Band Lock` | Which 5G bands the router may use, alongside the existing `LTE Band Lock Mask` |
| `Roaming State`, `Network Mode Config` | Whether the SIM is roaming, and whether the router chooses your mobile operator itself or uses one you picked by hand |
| `RSSI`, `SINR` | Signal strength and signal-to-noise for whichever radio is serving, where the router reports them without naming the technology. On firmware that leaves `LTE RSSI` and `LTE SNR` blank (such as the MC888 Pro), these two carry those readings |

---

| Acronym | Means | Think Of | Answers |
| :-- | :-- | :-- | :-- |
| **SNR** | Signal-to-Noise Ratio | **"Signal Quality"** | _How fast will this actually go?_ |
| **RSRP** | Reference Signal Received Power | **"Signal Strength"** | _Do I have coverage at all?_ |
| **RSRQ** | Reference Signal Received Quality | **"Connection Congestion"** | _Is the channel congested/busy?_ |
| **RSSI** | Received Signal Strength Indicator | **"Total Power"** | _How much raw RF energy reaches the modem?_ |

---

> [!TIP]
>
> Every signal entity carries an **`about`** note explaining what it measures, and most also give these threshold bands. Click the entity → **⋮ menu → Details**.

#### Treat these as a starting point, not a verdict

What counts as "good enough" is specific to your location. A reading that would be poor for someone 500m from a mast can be entirely fine at 4km on a quiet sector, because the two are limited by different things — interference in the first case, noise in the second.

So the more useful question is almost never _"is −95 dBm good?"_. It is:

- **Is this position better than that position?**
- **Is today worse than last week?**

Both are comparisons, and both need readings over time rather than the number on screen right now.

#### Establish your own baseline

When the connection is performing well, note your SNR, RSRP, and RSRQ values. **That is your reference.** A subsequent drop in SNR from 18 dB to 4 dB tells you far more than a generic lookup table.

#### Comparing over time (no code needed)

Individual readings fluctuate with radio traffic. Home Assistant can average readings for smooth comparison:

1. Go to **Settings → Devices & Services → Helpers → Create Helper**
2. Choose **Combine the state of several sensors** → **Statistics**
3. Select **`5G SNR`** (or **`LTE SNR`** if operating in LTE-only mode).
4. Set characteristic to **Arithmetic mean** and max age to **15 minutes**.

Use this smoothed sensor to compare different orientations or monitor historical degradation over time in a History card. Create a second one for RSRP if you are aligning an antenna.

#### Is there one number for overall quality?

Simple Answer — **No**

There is no standard formula combining SNR, RSRP and RSRQ into a single score, because the bottleneck limiting _your_ connection depends on whether your site is noise-limited or interference-limited. The two closest indicators are:

- **SNR** — the best single indicator of usable throughput.
- **`Signal Bars`** (0–5) — the router's own composite. Coarse and vendor-defined, but it is the manufacturer's own summary.

If you want one number on a dashboard, use SNR.

---

</details>

<br>

### 📉 Data Usage Tracking

Monitor monthly data consumption, active session totals, and upload/download speeds, plus estimated projected monthly (billing-cycle) data usage.

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

- **Monthly Data Usage**: Track your monthly download, upload and total data usage. See the [Data Usage Alert](#-data-usage-alert) example.
- **Session Usage**: Track your download and upload for the current data connection. It starts again from zero each time the connection reconnects.
- **Lifetime Totals**: **Total Data**, and **Total Received** and **Total Sent** _(disabled by default)_, running totals kept by the router that do not reset on the billing day.
- **Allowance & Threshold Info**: Visibility to the allowance limits and warning thresholds you set in the router web UI.

- **Projected Cycle Usage** (`sensor.zte_5g_data_projected_cycle_usage`): An estimate of where you will finish the cycle at your current rate. See [Data Usage Projection](#-data-usage-projection) below.
- **Download & Upload Speed**: Track your upload and download speeds. Note: This is valid, but only at the instant data was fetched from the router.

> [!NOTE] **Where these figures come from.**
>
> The monthly figures are read from the router, not measured by this integration. They move when the router's own counter moves, they follow its billing-cycle setting rather than the calendar month, and they are not your ISP's billing figure.
>
> **These figures can be changed from the router's web UI.** The Data Management page lets you reset the used-data counter to zero, and lets you set it to an arbitrary value. Either takes effect immediately, and the monthly sensors follow. Session usage is a separate counter and is unaffected.
>
> If you want a total that is independent of the router, create a Home Assistant [Utility Meter helper](https://www.home-assistant.io/integrations/utility_meter/) with the monthly total as its source. It counts only from the point you create it.

| Data Sensors | Data Diagnostics |
| :-: | :-: |
| ![Data Sensors](.github/images/zte_5g_data_screen_mini.png) | ![Data Diagnostics](.github/images/zte_5g_data_diags.png) |

---

</details>

<br>

### 🔮 Data Usage Projection

**Projected Cycle Usage** answers the question standard usage counters do not: _am I on course to stay within or exceed my allowance?_

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

See the [Projected Overage Alert](#-projected-overage-alert) automation example.

The forecast projects end-of-month usage by applying your daily run-rate across the remaining cycle days. Day 1 readings clamp conservatively to prevent early swings; accuracy increases steadily from day 2 onward.

![Use vs Projected Use](.github/images/zte_5g_data_project.png)

| Attribute | Meaning |
| :-- | :-- |
| `confidence` | `low`, `medium`, or `high` — how much of the figure rests on observed usage rather than extrapolation. Reaches `high` around a quarter of the way through a cycle. |
| `basis` | How the estimate was calculated (e.g. `run_rate_only`). |
| `cycle_day` | Where you are in the cycle, e.g. `12 of 31`. |
| `cycle_start` | The date the current cycle began. |
| `cycle_source` | `router` when resolved from `Reset Day`, or `calendar_assumed` when defaulting to the 1st of the month. |

**It is not recorded in long-term statistics** by design. It is an end-of-cycle estimate useful for live alerting rather than historical tracking (historical data volume is already tracked by **Month Total**).

To avoid false alarms at cycle rollover, gate your automations on the `confidence` attribute:

```yaml
condition:
  - condition: template
    value_template: |
      {{ state_attr('sensor.zte_5g_data_projected_cycle_usage', 'confidence') != 'low' }}
```

**Billing Cycle Alignment**: The calculation synchronizes with the router's **Reset Day** (`sensor.zte_5g_data_reset_day`) if configured (and calendar month, if not set), automatically adjusting for varying month lengths.

---

</details>

<br>

### 📋 Essential Router Management

Reboot router hardware directly from Home Assistant and monitor data integrity with automated self-diagnostics.

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

- **Router Management**: Reboot the device directly from the HA UI, manually or from an automation. See the [Auto-Reboot on a Prolonged Outage](#-auto-reboot-on-a-prolonged-outage) example.
- **Uptime and Connection Time**:
  - **Device Uptime** is when the router last booted
  - **Connection Uptime** is when its current mobile data connection started. Each has a matching duration sensor, disabled by default, if you prefer a running time to a timestamp.
  - **Total Connected Time** adds up data-connection time across connections. The duration sensors display in hours and minutes. Some routers do not report their own uptime; on those, Device Uptime follows the data connection, the same as Connection Uptime, so a reconnect moves it as a reboot would.
- **Self-Diagnosis**: An **Integration Health** binary sensor reports if the integration is experiencing issues, including data fetches that _succeeded_ but return nothing usable, and a router login lockout. See [Self-Diagnosis](#-self-diagnosis) and the [Integration Health Problem Alert](#-integration-health-problem-alert) example.
- **Router and SIM State**: **Operator Provisioned** reports whether the router refuses to hand over its remote-management (TR-069) settings, which is usual on an operator-supplied unit and explains why some settings cannot be changed locally.
- **Firmware Update State** and **Firmware Update Result** report whether an update is running and how the last one ended. Both off by default.
- **WiFi Clients Connected** and **WiFi Enabled** report how many devices are on your WiFi and whether the radios are on. On by default, for routers with WiFi.
- _Disabled by default_: **Modem State**, **Connection Failure Count**, **SIM Lock State**, and **SIM PIN Attempts Remaining** and **SIM PUK Attempts Remaining** — a locked SIM presents as no service, which otherwise reads as a coverage fault.
- _Disabled by default_: **Login Attempts Remaining** — how many wrong passwords the router's login accepts before it locks everyone out for five minutes. It returns to 5 after a correct login.

| System Control | System Diagnostics |
| :-: | :-: |
| ![System Control](.github/images/zte_5g_system_controls.png) | ![System Diagnostics](.github/images/zte_5g_system_integration_health.png) |

---

</details>

<br>

### 🔄 Dynamic Polling

This integration features **dynamic polling**, the ability to pause polling completely or to change the polling interval.

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

- **Pause Polling**: Switch to halt polling when you need uninterrupted access to the router's web UI (ZTE only allows a single active login session). See the [Auto-Resume Polling](#-auto-resume-polling) example.
- **Configurable Update Interval**: Dynamically adjust the scan interval (30s to 1 hour, default `180` seconds) via a number entity or automation. See the [Dynamic Polling Interval](#-dynamic-polling-interval) example.
- **Actions Always Fetch**: Pressing **Refresh Now**, making a settings change (switch/select) or an SMS action fetches immediately **even while paused** — only scheduled polls are suppressed. See the [Morning Signal Report](#-morning-signal-report) example.
- **Standard System Option**: Also honors Home Assistant's **System options > Enable polling for changes** toggle.
- **Polls Ask for What Your Router Answers**: After the first poll, scheduled polls ask mainly for the values your router model has answered. See [Data Polling & 3-Strike Resilience](#-data-polling--3-strike-resilience).
- **Every Poll Is a Point Sample**: Router signal readings move every few seconds, and each poll captures one instant rather than an average.

![System Configuration Controls](.github/images/zte_5g_system_config.png)

---

</details>

<br>

### 🕓 Change History

Six values keep their own record of what they changed from and when: firmware, WAN IP, APN, cell ID, network provider and WAN mode.

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

Home Assistant forgets a text value after ten days. These six keep their history, so you can still see a firmware change your operator made months ago.

| Sensor | Counter | Counter default |
| :-- | :-- | :-- |
| `Firmware Version` | `Firmware Changes` | **Enabled** |
| `WAN IP Address` | `WAN IP Changes` | Disabled |
| `Network APN` | `APN Changes` | Disabled |
| `Cell ID` | `Cell Changes` | Disabled |
| `Network Provider` | `Provider Changes` | Disabled |
| `WAN Operating Mode` | `WAN Mode Changes` | Disabled |

Each sensor on the left carries **`history`**, **`previous_version`** and **`last_changed`** attributes. Click the entity → **⋮ menu → Details** to read them.

The counters put the same changes on a graph, and they reach [long-term statistics](#-long-term-statistics-lts).

See the [Firmware Change Notification](#-firmware-change-notification) and [Cell Tower Change Alert](#-cell-tower-change-alert) examples.

---

</details>

<br>

### 💬 SMS Management Actions

With SMS count and text sensors, plus monitoring and control via events and actions, you can **send, read and delete** Router SMS messages.

- See [SMS Actions](#-sms-actions) and [SMS Examples](#-sms-examples)
- **SMS Storage Full** warns when the router's message store is full, which stops new messages arriving. Enabled by default.

## 🔍 What You Get

This integration provides **132 entities** (depending on your firmware) organized into four logical devices: **System**, **Signal**, **Data**, and **SMS**.

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

| Sub-Device | Entities | Entity Types | Key Metrics | Disabled by Default |
| :-- | --: | :-- | :-- | :-- |
| ⚙️ **System** | 52 | 40 Sensors, 7 Binary Sensors, 2 Switches, 1 Number, 2 Buttons | Firmware, IP Addresses, Uptime, Connection Uptime, **Integration Health**, **Operator Provisioned**, **Firmware Changes**, Refresh Now, Reboot, Polling Controls | 33, including the five temperature sensors, Uptime Duration, Connection Duration, WAN Netmask, IMEI, SIM IMSI, SIM ICCID, Modem State, Connection Failure Count, SIM Lock State, SIM PIN and PUK Attempts Remaining, Login Attempts Remaining, WAN IP Changes, WAN Mode Changes, Firmware Update State, Firmware Update Result |
| 📶 **Signal** | 57 | 52 Sensors, 1 Binary Sensor, 3 Selects, 1 Switch | RSRP, RSRQ, SNR, PCI, Cell ID, Primary/Secondary Bands, **Data Connection**, APN Profile, APN Mode, Network Mode Selection | 25, including the four Carrier Aggregation Secondary Cell metrics, both 5G RSRP Antenna sensors, both 5G Band Lock sensors, RSSI, SINR, Roaming State, Network Mode Config, LTE Band Lock Mask, APN Changes, Cell Changes, Provider Changes, Neighbor Cells |
| 📈 **Data** | 18 | 17 Sensors, 1 Switch | Monthly Usage, **Projected Cycle Usage**, **Allowance**, **Reset Day**, **Alert Threshold**, Live Speed, Session Data | 5: Monthly Upload/Download/Total (Legacy GB sensors), Total Received, Total Sent |
| ✉️ **SMS** | 5 | 3 Sensors, 1 Binary Sensor, 1 Button | Unread Count, Total Msg, Recent Msg, **SMS Storage Full**, Delete All (one-click) | None |
| 🛠️ **Actions** | 5 | — | Send, Delete, Bulk-Delete and List SMS, **Reset Entities** | — |

> The full list, with the entity key and default state of every one, is in [`docs/all_sensors.md`](docs/all_sensors.md).

---

![Integration](.github/images/zte_5g_integration_screen.png)

---

> [!TIP]
>
> **Not sure what a sensor does?** Most entities carry a short built-in **About** note. Click the sensor to open it, use the **⋮ (three-dots) menu → Details**, and look for the **`about`** attribute — a one-line explanation of that sensor.
>
> ![About Attribute Example](.github/images/zte_5g_about_attribute.png)
>
> That is where the acronyms are decoded: **RSRP**, **RSRQ**, **SNR**, **PCI**, **eNodeB**, **ENDC**, **APN** and the rest each explain themselves in place, so you do not have to look them up to read your own dashboard.
>
> These **About** notes — and all other attributes this integration publishes — are set **unrecorded**. Home Assistant still shows them live in the entity's details, but **never writes them to the history/recorder database**. That keeps bulky or purely-informational values from bloating your database, while maintaining visibility to the current information.

---

> [!NOTE]
>
> Entity Visibility: To keep your Home Assistant UI clean, some entities are disabled by default. You can enable them via the Entities tab in the device settings.

---

> Defaults Match Your Model: Which entities start enabled depends on the router you have. An MC888 Pro reports its signal quality under names an MC7010 does not use, so **RSSI** and **SINR** are on for MC888 and and off for MC7010; an MC7010 has no WiFi of its own, so the two WiFi sensors are off there and on everywhere else. A model nobody has measured gets the standard set. Nothing is hidden — everything is one click away in the Entities tab, and the **Reset Entities** action below moves them in bulk.

---

> Tidying Up After Exploring: The **Reset Entities** action puts entity enabled states back in bulk, so you never have to click through dozens of them. It **previews by default** — run it, read the list, then run it again with `dry_run: false` to apply. `reset_to_default` returns to the curated set for your model, `disable_unavailable` and `disable_unknown` clear out what your router does not report, `enable_populated` turns on everything it does, and `exclude_entities` carries a handful through untouched. `save_snapshot` records your own set so `restore_snapshot` can bring it back later. Entities that were reporting values before are protected from the disable operations unless you set `include_ever_populated`.

---

> Change History: Six values — firmware, WAN IP, APN, cell ID, network provider and WAN mode — keep their own record of what they changed from and when. See [Change History](#-change-history).

---

</details>

<br>

### 🧩 Tailoring What's Monitored

**Installed with its defaults, this integration needs no adjustment** — everything works out of the box. But it exposes a lot, and you may not want all of it. You have options.

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

#### 1. Do nothing (the easy option)

If you're simply not interested in some sensors, **you don't need to do anything — just ignore them.** The overhead is minimal (a disabled entity costs nothing; even an enabled one is just a row on a card). If in doubt, leave everything as-is.

#### 2. Disable sensors or sub-devices (standard Home Assistant)

Use Home Assistant's built-in visibility controls — nothing specific to this integration:

- **One sensor:** click the entity → **⚙️ (settings)** → turn **Enabled** off.
- **A whole sub-device:** open its device page (e.g. _ZTE 5G Data_) → **⋮ menu → Disable device** — this disables every entity on that card at once.

Typical cases:

- If you never use the Router's SMS, you may not care about the **SMS** sensors.
- Not interested in data usage? You may not need the **Data** sub-device.
- Not monitoring **signal metrics**? You may have no use for the **Signal** sub-device.
- … and so on.

Disabled entities stay in the registry (greyed out) and can be re-enabled any time. This hides them from your UI; the integration still polls as normal.

![Signal Sensors](.github/images/zte_5g_disable_device.png)

---

</details>

<br>

### 📊 Long Term Statistics (LTS)

Home Assistant stores Long Term Statistics for numeric sensors that have a `state_class` set. This integration enables LTS only for sensors where long-term trend data is genuinely useful:

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

| Sensors with LTS enabled | Why |
| :-- | :-- |
| LTE & 5G signal metrics (RSRP, RSRQ, RSSI, SNR) | Track connection quality trends over time |
| Monthly data usage (Sent, Received, Total) | Monitor data consumption month-over-month |
| SMS counts (Unread, Total) | Track message volume over time |
| Signal Bars | Coarse signal summary over time |
| Secondary cell RSRP, RSRQ, SNR, RSSI _(disabled by default)_ | Same value as the primary metrics, for the aggregated carrier |
| 5G RSRP Antenna 1 and 2 _(disabled by default)_ | Comparing the two receivers over time is what makes a placement problem visible |
| Connection Failure Count _(disabled by default)_ | A rising count is only meaningful against its own history |

The following sensors have **no LTS** to avoid unnecessary database growth:

| Sensor | Reason |
| :-- | :-- |
| Upload / Download Speed | Instantaneous readings — history at poll intervals has limited analytical value |
| Session Sent / Received | Resets on every reconnect — not meaningful for long-term trends |
| Uptime Duration | Resets on reboot; predictable pattern adds no insight |
| Connection Duration | Resets at each data reconnect; Connection Uptime shows the same as a timestamp |
| Battery | Always 100% when plugged in |
| Legacy RSSI / RSCP (disabled) | Legacy metrics disabled by default |
| Projected Cycle Usage | An estimate of where the cycle ends up, useful now rather than as a history |
| SIM PIN Attempts Remaining, SIM PUK Attempts Remaining | Moves only on a failed unlock — a count, not a trend |
| Reset Day | A billing-cycle setting that changes infrequently |
| Allowance | A configured cap, not a measurement |
| Alert Threshold | Configuration setting; historical trend holds no analytical value |

> [!TIP]
>
> **Want to add a sensor to Long Term Statistics?**
>
> Add a `state_class` override via [Manual Customization](https://www.home-assistant.io/integrations/homeassistant/#manual-customization) in your `configuration.yaml`. For example, to track Upload Speed in LTS:
>
> ```yaml
> homeassistant:
>   customize:
>     sensor.zte_5g_data_upload_speed:
>       state_class: measurement
> ```
>
> Restart Home Assistant after saving. The sensor will begin accumulating LTS from that point forward.
>
> The inverse is also true, setting `state_class: none` will remove a sensor from LTS. This is a legitimate tactic, if you want to see a sensors value for this week (default retention), but not for this year.
>
> If you want to see the current value, but have no interest in short or long term history, you can [exclude a value from the Recorder](https://www.home-assistant.io/integrations/recorder/#configure-filter).
>
> And of course, if a particular sensor, or group of sensors is of no interest to you, you can very easily disable it. See [What You Get](#-what-you-get) above.

---

> [!NOTE]
>
> Remember you don't **need** to do **any** of this. These are _extra_ options for the Home Assistant user who wants _extra_ control.

---

</details>

<br>

## 🔘 Controls & Settings

Several settings are exposed as control entities so you can drive them from dashboards or automations, rather than reopening Configure:

### 🔧 Router Administration & Polling (System Device)

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

- **Pause Polling** (`switch.zte_5g_system_pause_polling`): Halt all polling when you need exclusive access to the router's web UI.
- **Polling Interval** (`number.zte_5g_system_polling_interval`): Adjust the scan interval slider (30s to 1 hour, default `180` seconds).
- **Refresh Now** (`button.zte_5g_system_refresh_now`): Trigger an immediate refresh (data fetch). **This works even while Pause Polling is on** — an explicit action always fetches, while scheduled polls stay paused. Refresh Now asks the router for every value it may report, including ones it has not reported before, where a scheduled poll asks mainly for the values your router is known to answer.
- **Reboot** (`button.zte_5g_system_reboot`): Reboot the router hardware directly from Home Assistant. The router is unreachable for a minute or two, and other controls show an error until it answers again. See [that error](#-the-router-is-restarting-or-the-router-is-disconnecting-its-data-connection-error).
- **ODU LED Switch** (`switch.zte_5g_system_odu_led_switch`, _disabled by default_): Turn the physical status LEDs of the outdoor unit on or off.

> [!NOTE]
>
> If the router refuses a control change — APN profile, network mode or ODU LED switch — Home Assistant reports an **error** on the action rather than silently reverting.

| System Configuration | System Control |
| :-: | :-: |
| ![System Configuration](.github/images/zte_5g_system_config_with_led.png) | ![System Control](.github/images/zte_5g_system_controls.png) |

---

</details>

<br>

### 📡 APN & Network Settings (Signal Device)

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

> [!WARNING]
>
> Switching APN can be an important and useful connectivity management tool. Bear in mind that your ISP may place restrictions on non-default APNs (reduced or no performance), so this is a proceed with caution and only if you know what you are doing area.

- **Data Connection** (`switch.zte_5g_signal_data_connection`): Turn the router's mobile data connection on or off, like the switch in the router's own web page. Turning it off or on takes up to a minute, and other controls show an error until it completes. See [that error](#-the-router-is-restarting-or-the-router-is-disconnecting-its-data-connection-error). **Data Connection Status** and **Connection Mode Status** show the connection's state and whether the router reconnects by itself.
- **APN Profile** (`select.zte_5g_signal_apn_profile`): In Manual mode, switch the active APN profile.
- **APN Selection Mode** (`select.zte_5g_signal_apn_selection_mode`): Toggle between `auto` and `manual` APN mode.
- **Network Mode Selection** (`select.zte_5g_signal_network_mode_selection`): Choose which mobile technologies the router may use. The list shows the options your router's own network mode page offers, read from the router, so it differs between models. The drop-down shows each option under the router's internal name; your router's web page shows the same option under a friendlier label. Two related sensors report on the same page: **Network Mode** shows the option in use, and **Network Mode Config** shows whether the router chooses your mobile operator automatically (`auto_select`) or uses one you picked by hand on its page (`manual_select`).

![Signal Config with APN](.github/images/zte_5g_signal_config_apn_dropdown.png)

Your router offers some of these, not all. If the drop-down shows the value on the left, your router's web page may show it under the label in the middle, and either way it means what the right-hand column says.

| Drop-down shows | Router web page may show | Meaning |
| :-- | :-- | :-- |
| `4G_AND_5G` | **Auto** | The router uses 5G where it can and falls back to 4G |
| `WL_AND_5G` | **5G NSA/LTE/3G** | The router uses 5G where it can and falls back to 4G, then 3G |
| `LTE_AND_5G` | **5G NSA** | 5G anchored to a 4G carrier (non-standalone) |
| `Only_5G` | **5G SA** | 5G standalone only, with no 4G anchor |
| `WCDMA_AND_LTE` | **LTE/3G** | 4G, falling back to 3G, with 5G off |
| `Only_LTE` | **4G Only** or **LTE Only** | 4G only, with 5G and 3G off |
| `Only_WCDMA` | **3G Only** | 3G only |

**The automatic option differs by model.** On the MC7010 it is `4G_AND_5G`, shown as **Auto**. On the MC888 Pro it is `WL_AND_5G`, shown as **5G NSA/LTE/3G**. Choose the automatic/default option unless you have a reason to restrict the router.

A value not in this table is one your router offers that has not been seen before. It still works: the integration offers only what your router's page offers.

**Automatic operator selection is where this drop-down applies.** With Network Mode Config at `auto_select`, the router picks your operator and the drop-down sets which technologies it may use: the automatic option allows all of them, the others restrict it. Picking an operator by hand is done on the router's own page, which lists the networks it finds. On the MC7010 that list showed 4G networks only, and choosing one set the mode to `Only_LTE`. **Choosing a different option here while Network Mode Config shows `manual_select` returns the router to automatic operator selection**, and the operator you picked is no longer used.

---

> [!WARNING]
>
> Values starting with `Only_` lock the radio to one technology. Where that technology's coverage is marginal, the router can lose its connection entirely and may not recover on its own. `Only_5G` is the most likely to do this.
>
> This is a risk of dropping your internet connection. The integration will let you change the setting back even with no connection, but **not** if you are reaching Home Assistant remotely (for example over a VPN) through this router.

#### **How APN selection behaves**

- **Choosing an APN Profile also switches the mode to Manual.** The router's command sets the profile and the mode together; there is no way to pick a profile without leaving auto. So the usual way to go manual is simply to choose the profile you want, not to change the mode first.

- **In Auto, the router uses the network's own default APN.** That default does not have to be one of your stored profiles, so the **APN Profile** selector may show unknown while you are perfectly well connected. Unknown there means "the APN in use is not one of your saved profiles" — not "no APN".

- **`sensor.zte_5g_signal_network_apn` is the authoritative value.** The APN Profile selector describes your stored _choice_; the **Network APN** sensor reports what the router is _actually connected with_. When the two disagree, believe the sensor. Use it in automations and templates rather than the selector.

- **The Default profile stores no APN.** Selecting it is a legitimate choice — the router's own page shows an empty APN field too — but because there is no value to report, **Network APN** reads `unknown` rather than a name. That is the profile working as intended, not a failed reading.

- **Profiles are created on the router, not here.** The integration selects among the profiles already stored on your router; it cannot add, edit or delete one — that is done on the router's own web page. A profile you add there appears in the **APN Profile** dropdown at the next poll, or immediately if you press **Refresh Now**. This integration lists up to ten APN Profiles.

- **Switching to Manual needs a profile to switch _to_.** The router refuses a mode change that does not name one, so if the APN currently in use is not among your saved profiles, choosing `manual` in **APN Selection Mode** reports an error asking you to pick from **APN Profile** instead. That is the route that works — it sets both at once.

---

</details>

<br>

### 📬 SMS Management Controls (SMS Device)

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

- **Delete All** (`button.zte_5g_sms_delete_all`): One-click UI button to clear stored inbox messages (see [SMS Actions](#-sms-actions) for service options).

![SMS Control](.github/images/zte_5g_sms_controls.png)

---

</details>

<br>

### 🔀 Data Limit Switch (Data Device)

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

**Data Limit Switch** (`switch.zte_5g_data_data_limit_switch`, on the **Data** device): Turn the router's own data cap on or off.

- The cap itself, its units and the alert threshold are set on the router — see [Data Usage Tracking](#-data-usage-tracking).

---

</details>

<br>

## 💬 SMS Actions

The SMS device has sensor entities that provide unread SMS count and latest message content plus a one-click **Delete All** button.

There is also an SMS received event and four SMS actions to **send, read and delete** SMS messages.

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

| SMS Screen | SMS Actions |
| :-: | :-: |
| ![SMS Screen](.github/images/zte_5g_sms_info.png) | ![SMS Actions](.github/images/zte_5g_action_list.png) |

- The `Recent Msg` sensor displays the most recent message received **OR** _sent_.
- In addition to the sensor entities, there is
  - A `zte_router_5g_sms_received` event for automation triggers ([example](#-alert-on-incoming-sms))
  - Four service actions for full programmatic control ([inbox cleanup](#-automated-inbox-maintenance) and [on-demand query](#-fetch-and-process-inbox-via-automation) examples).
- In the action examples below, the `entry_id:` of your router, where required, is drop-down menu selectable from the editor GUI.
- See [SMS Examples](#-sms-examples) for additional automation options.

### `zte_router_5g.send_sms`

<details>

<summary> &nbsp; &nbsp; Send an SMS message via the router.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Parameter Detail & YAML Example:
</summary><br>

| Parameter | Required | Description |
| :-- | :-- | :-- |
| `entry_id` | No | The router to use. Optional if only one router is configured. |
| `target` | **Yes** | Recipient phone number(s) (e.g. `+15555550123`). |
| `message` | **Yes** | Message content. Length limit depends on the characters used - see below. |

> [!NOTE]
>
> **How long can a message be?**
>
> | Message contains | Fits in one SMS | Maximum accepted |
> | :-- | :-- | :-- |
> | Only standard characters (letters, digits, common punctuation) | **160** | **765** |
> | Any emoji, curly quote, or other special character | **70** | **335** |
>
> A single special character changes the encoding for the **whole** message, which is why the second row is so much shorter. Longer messages are split into parts by the router and reassembled by the receiving phone, so they arrive as one message - but **your carrier charges for each part**. A 200-character plain-text alert is 2 parts; the same text with one emoji is 3.
>
> Going over the maximum is rejected with an error naming the limit that applied, rather than being silently cut short.

```yaml
action: zte_router_5g.send_sms
data:
  target: "+15555550123"
  message: "ZTE Router Test SMS Message"
```

![SMS Send Action](.github/images/zte_5g_action_send_sms.png)

---

</details>

<br>

### `zte_router_5g.get_sms_list`

<details>

<summary> &nbsp; &nbsp; Fetch a list of SMS messages with action response support.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Parameter Detail & YAML Example:
</summary><br>

Fetch a list of SMS messages. Supports **Action Responses** — use the output directly in automations and scripts.

| Parameter | Required | Default | Range | Description |
| :-- | :-- | :-- | :-- | :-- |
| `entry_id` | No | — | — | The router to use. Defaults to your only router; required if more than one is configured. |
| `page` | No | `1` | 1–100 | Page number for pagination. |
| `count` | No | `20` | 1–50 | Messages per page. |
| `box_type` | No | `0` | See below | Mailbox to read from. `0` reads every box. |

**`box_type` values:** `0` All Boxes _(default)_ · `1` Local Inbox · `2` Local Sent · `3` Local Draft · `5` SIM Inbox · `6` SIM Sent · `7` SIM Draft · `8` Mix Inbox · `9` Mix Sent · `10` Mix Draft

**Response — each message in `messages`:**

| Field     | Type    | Description                                                  |
| :-------- | :------ | :----------------------------------------------------------- |
| `index`   | Integer | Storage index — pass to `delete_sms` to delete this message. |
| `phone`   | Text    | Sender's phone number.                                       |
| `content` | Text    | Message body.                                                |
| `date`    | Text    | Date/time string.                                            |
| `read`    | Boolean | `true` if read, `false` if unread.                           |

```yaml
action: zte_router_5g.get_sms_list
data:
  count: 20
  box_type: 1
response_variable: inbox
```

![SMS Get Action](.github/images/zte_5g_action_get_sms_result.png)

---

</details>

<br>

### `zte_router_5g.delete_sms`

<details>

<summary> &nbsp; &nbsp; Delete a single SMS by its storage index.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Parameter Detail & YAML Example:
</summary><br>

Delete a single SMS by its storage index. Use the `index` field from `get_sms_list` or from the `zte_router_5g_sms_received` event.

| Parameter | Required | Description |
| :-- | :-- | :-- |
| `entry_id` | No | The router to use. Defaults to your only router; required if more than one is configured. |
| `index` | **Yes** | Storage index of the message to delete (integer ≥ 0). |

```yaml
action: zte_router_5g.delete_sms
data:
  index: 3
```

![SMS Delete Action](.github/images/zte_5g_action_delete_sms.png)

---

</details>

<br>

### `zte_router_5g.delete_all_sms`

<details>

<summary> &nbsp; &nbsp; Bulk delete SMS messages from the router inbox.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Parameter Detail & YAML Example:
</summary><br>

> The **Delete All** button entity is a simple one-click UI control with no parameters. The `delete_all_sms` service action below is the programmable equivalent and accepts a `keep_last` parameter to preserve recent messages.
>
> Every SMS deletion is verified. The router answers `success` as soon as it accepts the command, so the integration re-checks the SMS boxes until the message is gone. Both device and SIM SMS stores are checked.

| Parameter | Required | Default | Range | Description |
| :-- | :-- | :-- | :-- | :-- |
| `entry_id` | No | — | — | The router to use. Defaults to your only router; required if more than one is configured. |
| `keep_last` | No | `0` | 0–50 | Number of most recent messages to preserve. `0` deletes all. |

```yaml
action: zte_router_5g.delete_all_sms
data:
  keep_last: 2
```

![SMS Delete All Action](.github/images/zte_5g_action_delete_all_sms.png)

---

</details>

<br>

### `zte_router_5g_sms_received` Event

<details>

<summary> &nbsp; &nbsp; Event payload fields fired when a new incoming SMS is received.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Detail:
</summary><br>

Fires automatically when a new incoming SMS is detected. Use as an automation trigger.

| Field | Type | Description |
| :-- | :-- | :-- |
| `entry_id` | Text | Config entry ID of the router that received the message. |
| `phone` | Text | Sender's phone number. |
| `content` | Text | Message body. |
| `date` | Text | Date/time of the message. |
| `index` | Integer | Storage index — pass directly to `delete_sms` to delete after processing. |

See [Alert on incoming SMS](#-alert-on-incoming-sms) example.

</details>

---

</details>

<br>

## 🧹 Reset Entities Action

`zte_router_5g.reset_entities` manages which entities are enabled, in bulk. It exists because exploring an integration means enabling everything, and getting back to a useful set otherwise means clicking through dozens of entities or deleting and re-adding the config entry — which destroys custom names, dashboard bindings and long-term statistics.

**It previews by default and changes nothing until you say so.** Every run returns what it would do; only `dry_run: false` applies it.

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

### What each option does

| Option | Default | Effect |
| :-- | :-- | :-- |
| `dry_run` | `true` | Report what would change and change nothing |
| `reset_to_default` | `false` | Return every entity to the state this integration ships **for your router model** |
| `enable_populated` | `false` | Turn on every entity your router currently supplies a value for |
| `disable_unavailable` | `false` | Turn off entities showing Unavailable |
| `disable_unknown` | `false` | Turn off entities showing Unknown |
| `include_ever_populated` | `false` | Let the two Disable options also act on entities that have reported a value before |
| `preserve_user_customized` | `false` | Leave alone any entity **you** switched off |
| `exclude_entities` | empty | Entities to leave exactly as they are, whatever else runs |
| `save_snapshot` | `false` | Record which entities are enabled now, as your own set |
| `restore_snapshot` | `false` | Return to the set you saved earlier |

Nothing happens with every option at its default — a choice has to be made deliberately.

### The usual sequence

Enable everything from the device page to see what your router offers, then:

```yaml
# 1. See what going back to the defaults would do.
action: zte_router_5g.reset_entities
data:
  reset_to_default: true
```

Read `changes.to_disable` in the response. If two of them are worth keeping, carry them through:

```yaml
# 2. Apply it, keeping the two you want.
action: zte_router_5g.reset_entities
data:
  reset_to_default: true
  dry_run: false
  exclude_entities:
    - sensor.zte_5g_signal_lte_band_lock_mask
    - sensor.zte_5g_system_sim_iccid
```

Or, once your set is how you want it, save it and return to it whenever:

```yaml
action: zte_router_5g.reset_entities
data:
  save_snapshot: true
  dry_run: false
```

### Two protections worth knowing about

**Entities that have reported a value before are not disabled** by `disable_unavailable` or `disable_unknown`. Your 5G sensors are Unavailable whenever the router drops to 4G, and turning them off then is almost never what you meant — nothing turns them back on when 5G returns. Set `include_ever_populated: true` if you genuinely want them gone.

**Controls are never disabled by those options either.** A button's state is the time it was last pressed, so one you have never pressed reads Unknown — without this, `disable_unknown` would switch off Refresh Now, Reboot Router and Delete All SMS, including the button you would reach for to undo it.

### What it refuses

The action stops with an error rather than guessing when the request has no single meaning: `reset_to_default` and `restore_snapshot` together, since each sets a different starting point; `save_snapshot` alongside anything that changes things, since a snapshot records what you have rather than what a call is about to make of it; `restore_snapshot` with nothing saved; and any run while the router is unreachable, since what each entity is reporting cannot be judged during an outage.

</details>

---

## 💡 Example Automations

> [!NOTE]
>
> Entity IDs are derived from your gateway/sub-device names (e.g. `sensor.zte_5g_...`) and **may differ between installs**, or if you have renamed entities or devices. Use the entity picker in the Automation editor rather than copying the IDs below verbatim. The examples are illustrative.

---

> [!NOTE]
>
> The Automation examples below use the `note:` functionality introduced in Home Assistant 2026.6 as a way to document/comment Automations that is permanent and **not** stripped out by the editor. If using an older version of Home Assistant you may need to remove the `note:` sections.

---

> [!NOTE]
>
> Use your own preferred Automation notifier

<details>

<summary>&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Notification Options:
</summary><br>

Replace

```yaml
action: notify.persistent_notification
```

with

```yaml
action: notify.send_message
target:
  entity_id: notify.your_specific_phone
```

---

</details>

### 💬 SMS Examples

#### 📨 Alert on Incoming SMS

<details>

<summary> &nbsp; &nbsp; This automation fires when a new SMS is detected and generates a notification.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Automation Detail:
</summary><br>

```yaml
alias: "ZTE SMS: Alert on New SMS"
description: "Forwards the content of any newly received SMS to a notification"
mode: queued
max: 10
triggers:
  - trigger: event
    event_type: zte_router_5g_sms_received
    note: |
      Fires once per genuinely new message. Messages already on the
      router when Home Assistant starts are recorded silently as a
      baseline, so a restart never replays your whole inbox into this
      automation.
actions:
  - action: notify.persistent_notification
    data:
      title: "New SMS from {{ trigger.event.data.phone }}"
      message: "{{ trigger.event.data.content }}"
    note: |
      The event payload carries phone, content, date and index. Use
      index with the delete_sms action if you want to remove the
      message after handling it.
```

> [!NOTE]
>
> `mode: queued` — several messages can arrive in one poll cycle, and the default `single` mode could silently drop all but the first.

---

</details>

#### 🧹 Automated Inbox Maintenance

<details>

<summary> &nbsp; &nbsp; Keep your router's SMS storage clean by automatically deleting old messages while keeping the most recent ones for safety.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Automation Detail:
</summary><br>

```yaml
alias: "ZTE SMS: Weekly Inbox Cleanup"
description: "Deletes stored SMS weekly, keeping the five most recent"
mode: single
triggers:
  - trigger: time
    at: "03:00:00"
    note: Overnight, so the deletion never competes with a poll you are watching.
conditions:
  - condition: time
    weekday:
      - sun
    note: Weekly is usually enough; raise the frequency if your router fills up faster.
actions:
  - action: zte_router_5g.delete_all_sms
    data:
      keep_last: 5
    note: |
      keep_last preserves the newest N messages. Set it to 0 to clear
      the inbox entirely. The action refreshes the coordinator
      afterwards, so the SMS counters update immediately rather than
      at the next scheduled poll - and it does so even if Pause
      Polling is on.
```

---

</details>

#### 📜 Fetch and Process Inbox via Automation

<details>

<summary> &nbsp; &nbsp; Example of using the `get_sms_list` action response in an automation to count messages from a specific sender.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Automation Detail:
</summary><br>

```yaml
alias: "ZTE SMS: Count OTP Messages"
description: "Queries the inbox on demand and counts messages from one sender"
mode: single
triggers:
  - trigger: time
    at: "09:00:00"
    weekday:
      - mon
      - wed
      - fri
actions:
  - action: zte_router_5g.get_sms_list
    data:
      count: 50
    response_variable: inbox
    note: |
      This action performs its own fetch rather than reading the
      Recent Msg sensor, so it keeps working even if the SMS entities
      are disabled - and it returns the full message list, which is
      far too bulky to hold as a sensor attribute.
  - action: notify.persistent_notification
    data:
      message: |
        You have {{ inbox.messages | selectattr('phone', 'search', 'MY_BANK') |
        list | count }} messages from your bank in the inbox.
    note: |
      Each entry in inbox.messages has index, phone, content, date and
      read. The search filter supports substring and regex matches;
      use index to feed the delete_sms action.
```

---

</details>

### 📡 Connection, Data & Signal Automations

#### 📡 APN Failover & Network Selection

<details>

<summary> &nbsp; &nbsp; Automatically switch to a backup APN profile if the primary connection goes offline.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Automation Detail:
</summary><br>

> [!WARNING]
>
> Switching APN can be an important and useful connectivity management tool. Bear in mind that your ISP may place restrictions on non-default APNs (reduced or no performance), so this is a proceed with caution and only if you know what you are doing area.

```yaml
alias: "ZTE APN: Switch Profile on Network Failure"
description: "Switch to a backup APN profile if the primary data connection drops."
mode: single
triggers:
  - trigger: state
    entity_id: sensor.zte_5g_signal_data_connection_status
    to: "ppp_disconnected"
    not_from:
      - "unknown"
      - "unavailable"
    for: "00:05:00"
    note: |
      The integration already holds last-known values for three consecutive
      failed polls before reporting anything, so a value that has stayed
      "ppp_disconnected" for five minutes is a real outage rather
      than a blip. not_from suppresses transitions coming directly
      out of unknown or unavailable states.
conditions:
  - condition: state
    entity_id: switch.zte_5g_signal_data_connection
    state: "on"
    note: |
      Only an outage you did not ask for. With the Data
      Connection switch off, the disconnect is deliberate.
  - condition: state
    entity_id: select.zte_5g_signal_apn_profile
    state: "primary_apn"
    note: |
      Only fail over from the primary. Without this the automation
      would flap back and forth every time the backup APN also
      dropped.
actions:
  - action: select.select_option
    target:
      entity_id: select.zte_5g_signal_apn_profile
    data:
      option: "backup_apn"
    note: |
      Replace both profile names with values from your own router -
      the options come from the APN profiles it actually has
      configured. Selecting an option forces an immediate poll, so the
      change is reflected in Home Assistant right away.
```

---

</details>

#### 🚨 Data Usage Alert

<details>

<summary> &nbsp; &nbsp; Monitor your data consumption and get notified when you approach your monthly limit.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Automation Detail:
</summary><br>

```yaml
alias: "ZTE Data: High Data Usage Alert"
description: "Notifies once when monthly data crosses a threshold"
mode: single
triggers:
  - trigger: numeric_state
    entity_id: sensor.zte_5g_data_monthly_total
    above: 500
    note: |
      This assumes the data sensors display in GB which is the
      default. If you have changed the display units, adjust the
      threshold.
actions:
  - action: notify.persistent_notification
    data:
      title: "ZTE Data: High Usage Alert"
      message: |
        Monthly data usage has reached
        {{ states('sensor.zte_5g_data_monthly_total') | float(0) | round(0) }}
        {{ state_attr('sensor.zte_5g_data_monthly_total', 'unit_of_measurement') }}.
    note: |
      Reading the unit from the entity keeps the message correct whether
      you are displaying GB, MB or bytes. A numeric_state trigger fires
      only on crossing the threshold, notifying once rather than on every
      subsequent poll above the threshold.
```

---

</details>

#### 🔮 Projected Overage Alert

<details>

<summary> &nbsp; &nbsp; Warn when you are on course to exceed your monthly data allowance, rather than waiting until you already have.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Automation Detail:
</summary><br>

Uses the data allowance set on the router under Data Management. If you do not use this, change the "above:" setting to an actual number, say 1000 for 1TB.

```yaml
alias: "ZTE Data: Projected Overage Alert"
description: "Warns when the projected end-of-cycle usage is set to exceed the allowance"
mode: single
triggers:
  - trigger: numeric_state
    entity_id: sensor.zte_5g_data_projected_cycle_usage
    above: sensor.zte_5g_data_allowance
    for:
      hours: 2
    note: |
      The threshold follows the router's configured allowance.
      If you do not have a data plan configured on the router,
      replace the entity_id above with a fixed number (e.g. 500
      for 500 GB). The two-hour duration rides out short spikes
      in usage projection.
conditions:
  - condition: template
    value_template: |
      {{ state_attr('sensor.zte_5g_data_projected_cycle_usage', 'confidence') != 'low' }}
    note: |
      Skips early cycle days when the projection baseline is too
      short and swings widely.
actions:
  - action: notify.persistent_notification
    data:
      title: "ZTE Data: Projected to Exceed Allowance"
      message: |
        On current usage this cycle is projected to finish at 
        {{ states('sensor.zte_5g_data_projected_cycle_usage') | float(0) | round(0) }} 
        {{ state_attr('sensor.zte_5g_data_projected_cycle_usage', 'unit_of_measurement') }} 
        - day {{ state_attr('sensor.zte_5g_data_projected_cycle_usage', 'cycle_day') }}, 
        confidence {{ state_attr('sensor.zte_5g_data_projected_cycle_usage', 'confidence') }}.
    note: |
      Including the confidence level in the message tells you how
      much weight to give the warning.
```

---

</details>

#### 📶 Signal Quality Alert

<details>

<summary> &nbsp; &nbsp; Monitor for poor connection quality based on 5G status and signal metrics.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Automation Detail:
</summary><br>

```yaml
alias: "ZTE Signal: Poor Quality Connection Alert"
description: "Notifies when connection quality degrades on any of four measures"
mode: single
triggers:
  - trigger: state
    entity_id:
      - binary_sensor.zte_5g_signal_best_connection
    to: "off"
    from: "on"
    for: "00:05:00"
    note: |
      Best Connection is on only when the router has BOTH 5G ENDC and
      LTE carrier aggregation active.
  - trigger: state
    entity_id:
      - sensor.zte_5g_signal_network_type
    not_to:
      - "ENDC"
      - "unknown"
      - "unavailable"
    for: "00:05:00"
    note: |
      Dropped off 5G NSA entirely. Ignores unknown and unavailable
      states so reboots or transient polling failures do not trigger
      false alerts.
  - trigger: state
    entity_id:
      - sensor.zte_5g_signal_carrier_aggregation
    not_to:
      - "ca_activated"
      - "unknown"
      - "unavailable"
    for: "00:05:00"
    note: |
      Lost LTE carrier aggregation. Ignores unknown and unavailable
      states so reboots or transient polling failures do not trigger
      false alerts.
  - trigger: numeric_state
    entity_id:
      - sensor.zte_5g_signal_signal_bars
    below: 4
    for: "00:05:00"
    note: |
      Signal bars is the router's own 0-5 summary. Prefer RSRP or SNR
      if you want a physically meaningful threshold; bars is coarse
      but matches what the router's own UI shows.
conditions:
  - condition: template
    value_template: "{{ states('sensor.zte_5g_signal_network_type') not in ['unknown', 'unavailable'] }}"
    note: |
      Ensures the network state is valid before checking degradation
      conditions, preventing false evaluation when entities are
      temporarily unavailable.
  - condition: or
    conditions:
      - condition: numeric_state
        entity_id: sensor.zte_5g_signal_signal_bars
        below: 4
      - condition: state
        entity_id: binary_sensor.zte_5g_signal_best_connection
        state:
          - "off"
      - condition: not
        conditions:
          - condition: state
            entity_id: sensor.zte_5g_signal_carrier_aggregation
            state:
              - ca_activated
      - condition: not
        conditions:
          - condition: state
            entity_id: sensor.zte_5g_signal_network_type
            state:
              - ENDC
    note: |
      Re-checking the same four measures as conditions means the
      notification only fires if the degradation is still true when
      the action runs, not merely when one of them briefly flickered.
actions:
  - action: notify.persistent_notification
    data:
      title: "Poor Signal Quality Detected"
      message: |
        The router connection quality is poor.
        - 5G ENDC: {{ states('sensor.zte_5g_signal_network_type') }}
        - Best Connection: {{ states('binary_sensor.zte_5g_signal_best_connection') }}
        - Signal Bars: {{ states('sensor.zte_5g_signal_signal_bars') }}
        - CA: {{ states('sensor.zte_5g_signal_carrier_aggregation') }}
    note: |
      Reporting all four values together tells you which one actually
      degraded, which is what you need to decide whether to reposition
      the router or just wait it out.
```

---

</details>

#### 📻 Cell Tower Change Alert

<details>

<summary> &nbsp; &nbsp; Be told when the router moves to a different cell, which often explains a sudden change in speed or signal.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Automation Detail:
</summary><br>

```yaml
alias: "ZTE Signal: Serving Cell Changed"
description: "Notifies when the router attaches to a different cell tower"
mode: single
triggers:
  - trigger: state
    entity_id: sensor.zte_5g_signal_cell_id
    not_from:
      - "unknown"
      - "unavailable"
    not_to:
      - "unknown"
      - "unavailable"
    note: |
      Fires only when the serving cell ID changes to another valid
      cell ID, ignoring unknown or unavailable transitions during
      restarts or connection blips.
actions:
  - action: notify.persistent_notification
    data:
      title: "ZTE: Serving Cell Tower Changed"
      message: |
        Cell ID {{ trigger.from_state.state }} → {{ trigger.to_state.state }}
        Band: {{ states('sensor.zte_5g_signal_lte_active_band') }}
        RSRP: {{ states('sensor.zte_5g_signal_lte_rsrp') | float(0) | round(0) }} dBm
    note: |
      Reporting new cellular bands and RSRP levels alongside the
      tower ID explains sudden changes in throughput or reception.
```

---

</details>

<br>

### 🩺 System Health & Connectivity Alerts

#### 🩺 Integration Health Problem Alert

<details>

<summary> &nbsp; &nbsp; Be alerted when the integration's self-checks detect a persistent fault or change in router API responses.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Automation Detail:
</summary><br>

The **Integration Health** binary sensor turns on when the integration's self-checks find a problem — the router unreachable for several consecutive polls, an SMS endpoint that has stopped responding, or a poll that _succeeded_ but returned none of the fields the integration expects. It stays **available even when every other entity has gone unavailable**, so it can report the fault that made the others unreliable.

```yaml
alias: "ZTE Health: Integration Health Problem"
description: "Notifies when the integration's self-checks detect a persistent fault"
mode: single
triggers:
  - trigger: state
    entity_id: binary_sensor.zte_5g_system_integration_health
    to: "on"
    for:
      minutes: 10
    note: |
      The 10-minute buffer ensures transient timeouts or router
      reboots do not generate false alarms.
actions:
  - action: notify.persistent_notification
    data:
      title: ZTE Router 5G Monitor needs attention
      message: |
        Issues detected:
        {{ state_attr('binary_sensor.zte_5g_system_integration_health', 'issues')
           | join(', ') }}
        Last good update: {{ state_attr('binary_sensor.zte_5g_system_integration_health', 'last_good_update') }}
    note: |
      issues is a list of human-readable problem descriptions. The
      sensor also carries severity (ok / degraded / warning / error),
      degraded_capabilities, drift, repairs, and consecutive_failures.
```

> [!TIP]
>
> To alert only on the serious cases and ignore ordinary connectivity blips, add a condition on the `severity` attribute: `{{ state_attr('binary_sensor.zte_5g_system_integration_health', 'severity') == 'warning' }}` fires only for a suspected firmware API change. That condition does **not** raise a Repair — nothing in the Repairs panel can resolve a firmware change — so this attribute is how you catch it.

---

</details>

#### 🔄 Router Reboot Alert

<details>

<summary> &nbsp; &nbsp; Monitor and get alerted when the router restarts.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Automation Detail:
</summary><br>

> Reboot detection needs a router that reports its own uptime, as the MC7010 does. On a router that does not, such as the MC888 Pro, Device Uptime shows when the current data connection started, so this automation also fires when the data connection reconnects.

```yaml
alias: "ZTE Reboot: Router Reboot Alert"
description: "Notifies when the router uptime timestamp changes, indicating a restart"
mode: single
triggers:
  - trigger: state
    entity_id: sensor.zte_5g_system_device_uptime
    not_from:
      - unknown
      - unavailable
    not_to:
      - unknown
      - unavailable
    note: |
      Fires when the boot timestamp shifts, ignoring state dropouts
      caused by Home Assistant restarts or temporary disconnects.
actions:
  - action: notify.persistent_notification
    data:
      title: "ZTE Router Rebooted"
      message: "The router has rebooted. System Uptime: {{ states('sensor.zte_5g_system_device_uptime') }}"
```

---

</details>

#### 🔁 Auto-Reboot on a Prolonged Outage

<details>

<summary> &nbsp; &nbsp; Recover automatically from a stuck connection by restarting the router.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Automation Detail:
</summary><br>

> [!WARNING]
>
> This reboots your router unattended. Keep the trigger duration generous and `mode: single`, or a flapping connection can put the router into a reboot loop that stops it recovering on its own.

With **Connection Mode Status** at `manual_dial`, the router does not reconnect data after a reboot. Turn **Data Connection** back on, or set the router's connection mode to automatic.

```yaml
alias: "ZTE Reboot: Auto-Reboot on Prolonged Outage"
description: "Reboots the router after a sustained data outage"
mode: single
max_exceeded: silent
triggers:
  - trigger: state
    entity_id: sensor.zte_5g_signal_data_connection_status
    to: "ppp_disconnected"
    not_from:
      - "unknown"
      - "unavailable"
    for:
      minutes: 30
    note: |
      Deliberately long. Mobile networks drop and re-establish
      routinely, so this should only fire for an outage that
      has clearly stopped resolving itself.
      not_from suppresses transitions from unknown or unavailable.
conditions:
  - condition: state
    entity_id: switch.zte_5g_signal_data_connection
    state: "on"
    note: |
      Only an outage you did not ask for. With the Data
      Connection switch off, the disconnect is deliberate, and
      a reboot would reconnect it.
  - condition: state
    entity_id: binary_sensor.zte_5g_system_integration_health
    state: "off"
    note: |
      Cross-check against the integration's own health verdict. Health
      being off means polling is succeeding.
actions:
  - action: button.press
    target:
      entity_id: button.zte_5g_system_reboot
    note: The router is offline for a minute or two; sensors keep their last values.
  - delay:
      minutes: 10
    note: |
      Holding the automation open for 10 minutes with mode:single
      means it cannot re-trigger while the router is still coming back
      up.
  - action: notify.persistent_notification
    data:
      title: "ZTE Router Rebooted Automatically"
      message: |
        The data connection was down for 30 minutes, so the router was rebooted.
        Status is now: {{ states('sensor.zte_5g_signal_data_connection_status') }}
```

---

</details>

#### 🧩 Firmware Change Notification

<details>

<summary> &nbsp; &nbsp; Know when the router's firmware has been updated.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Automation Detail:
</summary><br>

Routers or your ISP can update firmware without prompting, so this is often the only notice you get that the router changed.

```yaml
alias: "ZTE Firmware: Firmware Version Changed"
description: "Notifies when the router reports a different firmware version"
mode: single
triggers:
  - trigger: state
    entity_id: sensor.zte_5g_system_firmware_version
    not_from:
      - "unknown"
      - "unavailable"
    not_to:
      - "unknown"
      - "unavailable"
    note: |
      Ignoring transitions to and from unknown or unavailable means a
      Home Assistant restart or a missed poll does not read as a
      version change.
actions:
  - action: notify.persistent_notification
    data:
      title: "ZTE Router Firmware Changed"
      message: |
        Firmware version changed: {{ trigger.from_state.state }} → {{ trigger.to_state.state }}
```

---

</details>

### 🔄 Polling Control Automations

#### 🔁 Auto-Resume Polling

<details>

<summary> &nbsp; &nbsp; Ensure polling is turned back on automatically if someone forgets to resume it after managing the router.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Automation Detail:
</summary><br>

```yaml
alias: "ZTE Polling: Auto-Resume Polling"
description: "Turn polling back on after 1 hour if it was manually paused."
mode: single
triggers:
  - trigger: state
    entity_id: switch.zte_5g_system_pause_polling
    to: "on"
    for: "01:00:00"
    note: |
      Pausing frees the router's single login session so you can use
      its web UI.
      This is the safety net if you forget to switch polling back on.
actions:
  - action: switch.turn_off
    target:
      entity_id: switch.zte_5g_system_pause_polling
    note: |
      Resuming triggers an immediate fetch, so the entities catch up
      straight away rather than waiting for the next scheduled poll.
```

---

</details>

#### 🔄 Dynamic Polling Interval

<details>

<summary> &nbsp; &nbsp; Poll frequently during the daytime and back off overnight to reduce load on the router and the database.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Automation Detail:
</summary><br>

```yaml
alias: "ZTE Polling: Set Polling Interval by Time of Day"
description: "Tightens poll interval during daytime and relaxes overnight"
mode: single
triggers:
  - trigger: time
    at: "07:00:00"
    id: "day"
    note: Switch to the responsive daytime cadence.
  - trigger: time
    at: "23:00:00"
    id: "night"
    note: Back off overnight.
actions:
  - choose:
      - conditions:
          - condition: trigger
            id: "day"
        sequence:
          - action: number.set_value
            target:
              entity_id: number.zte_5g_system_polling_interval
            data:
              value: 60
            note: |
              Poll every 60 seconds. Changing the interval applies immediately
              without reloading the integration, so no entity becomes briefly
              unavailable - and it also forces one fetch straight away.
      - conditions:
          - condition: trigger
            id: "night"
        sequence:
          - action: number.set_value
            target:
              entity_id: number.zte_5g_system_polling_interval
            data:
              value: 900
            note: |
              Poll every 15 minutes. Use the Pause Polling switch instead if
              you want no polling at all rather than less of it.
```

---

</details>

#### 🔍 Morning Signal Report

<details>

<summary> &nbsp; &nbsp; Send a status report each morning, triggering an explicit data fetch first so the reading is fully up to date.<br>
&nbsp; &nbsp; &nbsp; &nbsp; ➕ &nbsp; Click to Expand for Automation Detail:
</summary><br>

```yaml
alias: "ZTE Signal: Morning Signal Status Report"
description: "Forces a fresh data poll and sends a morning signal summary"
mode: single
triggers:
  - trigger: time
    at: "08:00:00"
actions:
  - action: button.press
    target:
      entity_id: button.zte_5g_system_refresh_now
    note: |
      Refresh Now fetches immediately even if Pause Polling is on.
  - delay:
      seconds: 15
    note: Allows coordinator fetch to finish before reading states.
  - action: notify.persistent_notification
    data:
      title: "ZTE Morning Router Report"
      message: |
        Network: {{ states('sensor.zte_5g_signal_network_type') }}
        Bars: {{ states('sensor.zte_5g_signal_signal_bars') }}/5
        LTE RSRP: {{ states('sensor.zte_5g_signal_lte_rsrp') | float(0) | round(0) }} dBm
        5G RSRP: {{ states('sensor.zte_5g_signal_5g_rsrp') | float(0) | round(0) }} dBm
        Monthly data: {{ states('sensor.zte_5g_data_monthly_total') | float(0) | round(0) }} {{ state_attr('sensor.zte_5g_data_monthly_total', 'unit_of_measurement') }}
        Reading taken: {{ states('sensor.zte_5g_system_last_updated') }}
```

---

</details>

## 📥 Installation

### ✨ Marketplace / HACS (Recommended)

[![Open your Home Assistant instance and open a repository inside the Home Assistant Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=PlayFaster&repository=ha-zte-router-5g-monitor&category=integration)

- **Marketplace (Home Assistant 2026.11+):**
  1. In **Settings > Marketplace**, select **Add from link** in the upper-right corner, enter `https://github.com/PlayFaster/ha-zte-router-5g-monitor`, and click **Add** (prompts for GitHub device sign-in).
  2. Click **Install** (or use the **shortcut badge** above, then click **Install**).
  3. Add the integration when prompted (or restart if a repair appears under **Settings > System > Repairs**).
- **HACS (Home Assistant < 2026.11):**
  1. In **HACS**, open the `⋮` menu -> **Custom repositories**, and add `https://github.com/PlayFaster/ha-zte-router-5g-monitor` with Type `Integration`.
  2. Search for "ZTE Router 5G Monitor" and click **Download** (or use the **shortcut badge** above, then click **Download**).
  3. Restart Home Assistant, then go to **Settings > Devices & Services > Add Integration** and search for "ZTE Router 5G Monitor".

### 💾 Manual Installation

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

1. Download the [latest release](https://github.com/PlayFaster/ha-zte-router-5g-monitor/releases).
2. Copy the `custom_components/zte_router_5g` folder to your Home Assistant `custom_components` directory.
3. Restart Home Assistant.
4. Go to **Settings > Devices & Services > Add Integration** and search for "ZTE Router 5G Monitor".

---

</details>

<br>

### 🔄 Updating

Standard Marketplace / HACS custom-repository integration update behavior:

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

- **Marketplace (Home Assistant 2026.11+):** New releases appear under **Settings > Updates** (checked every 48 hours when GitHub is connected; not checked automatically without it). Update there, then restart Home Assistant.
- **HACS (Home Assistant < 2026.11):** New releases show up in **HACS** as normal. Update there, then restart Home Assistant.
- For manual installs: replace the `custom_components/zte_router_5g` folder and restart.
- Your settings and entity customizations carry over - Configure options, connection details, renamed entities, enabled/disabled choices, and dashboards.
- Any new entities in a release appear on the first restart after updating.

---

</details>

<br>

## 📋 Configuration

### 🔧 Initial Setup

Setup is handled entirely via the UI under **Settings > Devices & Services > Add Integration**.

You will need the same details that you use for the router's web UI:

- **Host** — Router IP Address (e.g., 192.168.0.1)
- **Username** — Optional. Leave blank unless your router's web page asks for one.
- **Password** — Admin password for the router web interface, required.
- **Name** — Custom prefix for all devices and entities (default: `ZTE 5G`). This determines entity IDs — e.g. the default produces `sensor.zte_5g_data_monthly_total`. Change this if you have multiple routers or prefer a different naming scheme.

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Screenshot:
</summary><br>

![Setup](.github/images/zte_5g_setup_info.png)

---

</details>

<br>

### 🔨 Runtime Options (Configure / Reconfigure)

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

After installation, open **Settings > Devices & Services > ZTE Router 5G Monitor > Configure** to adjust:

#### Connection Settings

| Option   | Description                                                |
| -------- | ---------------------------------------------------------- |
| Host     | Router IP address (change if the router's LAN IP changes). |
| Username | Router login username.                                     |
| Password | Leave blank to keep the current password                   |
| Name     | Custom prefix for all devices (default: `ZTE 5G`).         |

> [!TIP]
>
> Changing Name on the Reconfigure screen will change the name of the ZTE devices the integration provides, but will not change the individual sensor entity names. This only happens at set-up, not reconfigure.

![Reconfigure Screen](.github/images/zte_5g_reconfig_screen.png)

---

</details>

<br>

## 🔩 Under the Hood - Technical Architecture

### 🔄 Data Polling & 3-Strike Resilience

The integration uses a custom `DataUpdateCoordinator` designed for high stability:

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

- **Zero-Blocking Startup**: Home Assistant starts instantly. Hardware identity is loaded from memory, while the first poll happens quietly in the background.
- **Triggered Refresh**: Changing a setting, deleting SMS, or pressing **Refresh Now** fetches immediately for instant feedback. **Reboot** deliberately does not — the router is on its way down.
- **3-Strike Logic**: To prevent entities flickering to `Unavailable` during momentary router congestion or signal loss:
  1. **First failure** — logs a warning and holds the last known values until the next scheduled poll.
  2. **Second and third failures** — keep holding, logged at debug so a long outage does not flood the log.
  3. **Third failure** — **Integration Health** turns on, one cycle before anything disappears.
  4. **Fourth failure** — entities are marked `Unavailable` and an error is logged.
- **Auto-Recovery**: Once the router is back online, the integration restores all entities automatically.
- **Forced Refresh Always Fetches**: Every explicit action — **Refresh Now**, changing a setting, deleting an SMS — fetches immediately **even while Pause Polling is on**. Only scheduled polls respect the pause.
- **Polling Loop**: A core batch, a diagnostics batch and two SMS calls per cycle. The router caps a request by its **length**, not by how many values you ask for, so the readings are split across two batches by how important they are rather than crammed into one.
- **Polls Ask for What Your Router Answers**: After the first poll, a scheduled poll asks mainly for the values your router has reported and for the entities you have enabled. A full poll, every 30 polls, daily, and on **Refresh Now**, looks for anything new, so a value your router starts reporting is picked up. A value your router reported once is still asked for while it reads empty, so a 5G reading returns on the first poll after 5G does.
- **Per-Endpoint Resilience**: The SMS endpoints and the diagnostics batch each carry their **own** strike budget. If one stops responding while the main fetch keeps working, only the entities it feeds are affected — Signal and Data keep updating. In practice you may see a handful of the disabled-by-default diagnostic entities go `Unavailable` on their own; that is the design working, not a fault, and the **Integration Health** sensor names which capability degraded.
- **What is in the main fetch**: everything shown by default — signal, data usage, connection state, SMS counts and the router's identity. Diagnostics, the temperature sensors and the router's own settings ride the second batch, so a problem there can never blank the readings you actually watch.

---

</details>

### 🩺 Self-Diagnosis

Connection failures are visible already: entities go `Unavailable`. The gap this fills is the failure Home Assistant **cannot** see — a poll that _succeeds_ while the data is wrong.

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

The **Integration Health** binary sensor (System device) reports:

- **Total outage** — the router unreachable. Flagged on the **first** failure at startup (there are no held values, so waiting would leave you with no explanation), or on the **third** consecutive failure at runtime. A success clears it in the same cycle.
- **Degraded capability** — an optional endpoint that has exhausted its own strike budget.
- **Firmware API changes (`drift`)** — a successful response containing none of the fields the integration expects, which usually means a router firmware update renamed or changed them.
- **Login lockout** — the router locks every login for five minutes after five wrong passwords. While a lockout runs, Integration Health reports it with the seconds left. When only one attempt is left, the integration sends no login of its own and reports that the login is withheld, so it never spends the last attempt. A correct sign-in at the router's own page returns the count to five.

It is deliberately **available at all times**, including when every other entity has gone unavailable — a health sensor that disappears during an outage cannot explain the silence. See the [Integration Health Problem Alert](#-integration-health-problem-alert) example.

---

</details>

### 🔨 Repairs

Two conditions raise a card in Home Assistant's **Repairs** panel, and both need you to do something before they clear: the router **refusing the stored credentials**, and the router **not responding** over a sustained period.

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

| Condition | Detected State | Surface Reported | Actionable User Step |
| :-- | :-- | :-- | :-- |
| **Authentication Failed** | Router rejects stored credentials | **Repairs card** (`auth_failed`) & Integration Health (`error`) | Click **Fix** to open the re-authentication dialog and update credentials |
| **Sustained Outage** | 10 consecutive failed polls | **Repairs card** (`conn_error`) & Integration Health (`error`) | Check power, network path, or configured IP address |
| **Transient Glitch / Reboot** | 1–3 failed poll cycles | Integration Health (`error` during outage) | None (auto-clears on next successful poll) |
| **Firmware Schema Change** | Unrecognized or missing API fields | Integration Health (`severity: warning`, `drift` attr) | Check for integration updates or report issue |

- **Interactive Re-Authentication**: If your router password is changed or rejected, Home Assistant raises an interactive repair. Clicking **Fix** opens a re-authentication dialog directly, updating the stored credentials without having to remove or recreate the integration.
- **Actionable Issues (Repairs)**: A Repair issue is raised only when a condition persists across multiple polls and requires user intervention to resolve. Non-actionable anomalies (such as API drift) report on the Integration Health sensor attributes instead.

**A Repair also turns the Integration Health sensor on**, so an automation watching that sensor sees these two as well, without watching the panel. See [Self-Diagnosis](#-self-diagnosis).

> [!NOTE]
>
> A brief outage — a router reboot, a passing network glitch — deliberately does **not** raise a Repair. Integration Health turns on after three failed polls and entities go unavailable after four, keeping the Repairs panel quiet until a problem clearly persists.

---

</details>

### 🔐 Session Handling

The router permits only **one login session at a time**, and the most recent login terminates other active sessions. The integration releases its session when the config entry is unloaded, reloaded or removed.

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

**It recovers its session automatically.** The router allows one session at a time, so logging into its web UI ends the integration's. For reading, the integration notices and logs back in. For settings, it logs in fresh just before every change, and if the router still refuses the change it tries once more. Sending an SMS is never repeated, since a second attempt could deliver the message twice. A request that still fails **raises an error** rather than returning empty data, so an automation can tell "nothing to report" from "could not ask".

**It renews before the session expires.** Session lifetime varies by model and firmware: tests show sessions lasting from 15 seconds to a few minutes. The integration learns your router's own lifetime and renews inside it.

**A write and a poll take turns.** Both use the router's single session. A write waits up to three seconds for a poll to finish, then proceeds anyway.

**Logins take turns too.** Two logins at the same moment can have one refused, so the integration never starts a second before the first finishes.

---

</details>

### 🧬 Device Profile

Before writing anything, the integration reads the router's own web interface to learn how that firmware expects a write to be built.

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

- **What it learns**: the hash that signs a write, the two readings that feed it, which commands need no token at all, how the login form encodes a password, which reading the router treats as its own session flag, and what each command's fields are called on that firmware.
- **Why it has to.** Two routers in the same family differ. The MC7010 signs with MD5 and the MC888 Pro with SHA-256, and nothing either device _reports_ tells them apart — only the function named in its own pages. Of the 67 write commands the two share, 15 spell their fields differently.
- **When it runs**: once, in the background after the first poll, then cached. It is read again only when your router's firmware version changes, and never while a write is happening.
- **What it touches**: pages the router serves to anyone who opens its address. It writes nothing and changes nothing.
- **What happens when it cannot.** Each answer falls back on its own to what shipped before, so a router whose pages cannot be read is no worse off than it was.
- **Where to see it**: the diagnostics download publishes the profile, including anything it could not learn.

---

</details>

### 🆔 Identity & Stable Entities

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

- **IMEI-Based Identity**: The integration uses the router's unique hardware IMEI as the primary key. This ensures that even if your router's IP address changes (DHCP), Home Assistant will track the same device and preserve your history and automations.
- **Flat Identity Pattern**: Device information (Model, IMEI, Version) remains stable and visible even if the router is temporarily offline.
- **Reconfiguration**: If you change your router's IP or password, use the **Reconfigure** button on the integration card to update settings without losing any data.
- **Data Validation**: Router values are checked for validity against defined guard limits. Out-of-range sensor values (e.g., impossible signal metrics) are ignored or marked as `unknown` to ensure data integrity.

---

</details>

### 🔄 Dynamic Polling & Standard System Options

- **Both Available**: The integration provides dynamic polling controls, to pause polling or change polling interval. It also functions normally with the standard Home Assistant **System options** > **Enable polling for changes** toggle.

## ❓ FAQ & Troubleshooting

> [!TIP]
>
> The entries below cover the problems that come up most often. If you are working through one and not getting to a resolution, remember that "turning it off and on again" is a cliche for a reason.
>
> **Reboot the router, and restart Home Assistant, before declaring failure or seeking help.** While neither is guaranteed to fix your issue, they can be surprisingly effective.

### 🔌 Connection & Authentication

#### 🔌 **"Failed to connect to router" Error**

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

- Verify the IP address is correct (the ZTE default is usually `192.168.0.1`).
- Confirm the username and password are correct. The username is optional and varies by model and firmware.
  - The username and password are the same as you use to log in to the router via its web UI.
  - Username can be changed in the web UI, as well as password, so ensure you are using the current version of both.
- Ensure the router is powered on and reachable from your Home Assistant instance.

---

</details>

#### ⏳ **"The router is restarting" or "The router is disconnecting its data connection" Error**

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

You see one of these messages when you use a router control while the router is briefly offline:

- `The router is restarting. Try again in about N seconds.` You pressed **Reboot**. The router is unreachable for one to two minutes.
- `The router is disconnecting its data connection. Try again in about N seconds.` You turned the **Data Connection** switch off. The router is unreachable for up to a minute.
- `The router is reconnecting its data connection. Try again in about N seconds.` You turned the **Data Connection** switch on. The router keeps answering for a few seconds, then is unreachable for up to half a minute.

Until the router answers again, its controls, the SMS actions and **Refresh Now** are unavailable. Sensors keep their last values. Nothing needs fixing: everything works again as soon as the router is back.

---

</details>

#### 🔒 **Why can't I access the router web UI while this integration is running?**

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

- ZTE routers typically only allow **one simultaneous login session**.
- Use the **Pause Polling** switch in Home Assistant to halt polling before you log into the web UI.
- Resume polling when done!
- **Note:** logging into the web UI evicts the integration's session. The integration re-authenticates on its next poll, so this is harmless — but it is also why pausing is the tidier approach.
- Disabling or reloading the integration releases its session immediately, so you do not have to wait for it to time out.

---

</details>

<br>

### 🩺 Is the integration itself healthy?

The **Integration Health** sensor (`binary_sensor.zte_5g_system_integration_health`, on the System device) answers the question the other entities cannot: whether the integration is working, as distinct from whether the router is up.

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

It exists because the router can answer a poll _successfully_ while a whole capability is missing — SMS endpoints, diagnostics, monthly usage — in which case the affected sensors just go blank with no explanation anywhere. It reports:

| Attribute | What it tells you |
| :-- | :-- |
| `severity` | `ok` · `degraded` (a capability was lost) · `warning` (the data may be wrong) · `error` (unreachable) · `unknown` (nothing fetched yet). **Never blank** — see below |
| `issues` | Plain-language descriptions of what is wrong; empty when healthy |
| `degraded_capabilities` | Which parts of the router stopped answering, by name |
| `drift` | Set when the router's firmware appears to have renamed the fields this integration reads |
| `last_good_update` | When the last fully successful poll completed |

- **`severity` always has a value.** The list attributes are legitimately empty when everything is fine.
- **Always Available**: Unlike hardware entities that drop during an outage, this sensor stays active to report the cause.
- **Persistent Faults Only**: Flags after three consecutive failed poll cycles (or immediately on an uninitialized cold start) to avoid alerting on temporary blips.

---

</details>

### 📊 Diagnostics & Entity Values

#### ❔ **Some sensors showing "Unknown"**

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

- Most sensors showing okay with some unknown **is expected behavior**.
  - The integration fetches everything it can from the router.
  - Not every metric is provided by every ISP, firmware or network configuration.
  - 5G NR sensors will show "Unknown" when the router is operating in LTE-only mode.
  - Multiple (disabled-by-default) temperature elements are fetched, but no router uses _all_ of them. Some will always be unknown.

---

</details>

#### 🔨 **A "Router is not responding" Repair has appeared**

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

- This means the integration failed to reach the router **10 times in a row**, so the problem is not resolving on its own. This is not due to a reboot or a brief glitch.
- Work through the checks in the Repair itself, in order: power-cycle the router; check whether its IP address has changed (the Repair names the address currently configured, so you can compare); check whether the router's password was changed; check the network path between Home Assistant and the router.
- If the address or the password has changed, use **Reconfigure** on the integration to update it. A static DHCP reservation for the router prevents the address changing again.
- The Repair clears itself as soon as the router answers.

---

</details>

#### 🛑 **All sensors showing "Unavailable" or "Unknown"**

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

- This is normal during a router reboot or if the router is temporarily unreachable.
  - The integration will automatically recover once the connection is restored.
- If sensors do not recover, perform these checks:
  - Ensure you can log into the router's web UI (confirms it is up and the password is correct).
  - Check your Home Assistant logs for specific error messages.
  - Try **⋮ > Reload** on the integration card.
  - Delete and re-add the integration only if Reload does not help.

---

</details>

<br>

#### 🐛 **How do I download diagnostics?**

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

**Settings > Devices & Services > ZTE Router 5G Monitor > ⋮ (three dots) > Download diagnostics.**

Attach this file to GitHub issues so maintainers can inspect router firmware responses without exposing sensitive credentials or network details.

**It is redacted before it is written**, across multiple layers:

- **Blanked outright** — your password, username, IMEI, SIM IMSI/ICCID, and carrier identity.
- **Pseudonymized** — IP addresses, client MAC addresses, and cell tower identifiers become stable tokens (`ip-1`, `mac-1`, `cell-1`).
- **SMS Sanitized** — Message bodies and phone numbers are completely stripped.
- **Summarized** — internal hardware identifiers and connection tokens are redacted to structural shape summaries.
- **What stays** — firmware version, signal metrics, frequency bands, byte counters, uptime, and integration health metrics.

**It asks your router what else it can report.** Beyond the values the integration already reads, the download interrogates the router for fields this integration does not yet know about — it reads the router's own web interface to learn which field names that firmware uses, then asks for each one. On a model whose firmware spells things differently, this is what identifies the missing sensors.

> [!NOTE]
>
> **This takes a little longer than a normal download, and the browser gives no progress.** The download makes several hundred requests to your router while it works, and can take anything from 20 seconds to 4 minutes, so be patient and do not cancel it. Nothing about your router is changed: every request is a read.

Anything discovered this way is put through the same redaction as everything else, and values that look like credentials, locations, network names or subscriber identifiers are withheld — each field carries a note saying whether its value was published or held back.

> [!TIP] When reporting an issue for any router model or firmware variant, always attach this diagnostics file. It provides the maintainer with the exact parameter map and response shapes required to diagnose sensor availability or API differences quickly.

---

**If setup itself is failing**, there is no config entry yet, so there is nothing to download. Capture a log instead — add this to `configuration.yaml` and restart:

```yaml
logger:
  default: warning
  logs:
    custom_components.zte_router_5g: debug
```

Logs are then visible under **Settings > System > Logs** (click **Load Full Logs**).

> [!IMPORTANT]
>
> **Log files have NO redaction of any kind.** Nothing is stripped or pseudonymized, unlike the diagnostics file above. Review a log before pasting it anywhere.
>
> At `debug` this integration logs status messages, error text and the names of failing endpoints — not response payloads — so your password, session token and the **text** of your SMS messages are not written to it. Two things **can** appear: your **router's host or IP**, because HTTP error messages quote the request URL, and the **sender's number of an incoming SMS**, which is recorded at `info` level and so is present even if you never enable debug logging. The diagnostics file above removes both.

---

</details>

#### 🔄 **I deleted and re-added the integration for a fresh start - why did my settings and history come back?**

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

Because Home Assistant keeps most of it on purpose. This is **Home Assistant behavior, not something this integration controls**, and for most people it's the desirable outcome: re-add the same router and things carry on where they left off.

| What | How long Home Assistant keeps it | On re-add |
| :-- | :-- | :-- |
| **Long-term statistics** (long-range graphs, Energy dashboard) | Indefinitely — never deleted | Continue unbroken |
| **Recent detailed history** | Recorder retention (10 days by default) | Continues |
| **Entity IDs** (`sensor.…`) | Reused as long as nothing else has taken the name | Dashboards and automations keep working |
| Renames, icons, areas, labels, enabled/disabled state | **30 days**, in Home Assistant's entity registry | Restored |

The **30 days** applies only to that fourth row — the entity-registry customizations. Statistics aren't on a timer at all, and your entity IDs come back either way. So re-adding after a year still reconnects your graphs; you would just need to redo any renames. Restarting Home Assistant in between makes no difference to any of this.

**If you actually wanted a clean slate**, Home Assistant doesn't really offer one — and in practice you rarely need it. Two supported options exist:

- **Tools > Statistics** lists statistics whose entity no longer exists as _"There is no state available for this entity"_, and lets you delete them individually. Supported, immediate, no restart required.
- The **`recorder.purge_entities`** action drops recent history for entities you name. (It does not touch long-term statistics — use the screen above for those.)

Clearing the retained _entity-registry_ customizations is a different matter: it means hand-editing `.storage/core.entity_registry` with Home Assistant stopped. **Don't.** That single file holds the settings for every entity from every integration you run, and the risk of unintended damage far outweighs re-doing a few renames. Nothing about this integration needs it.

> [!TIP]
>
> If you're re-adding to fix a problem rather than to reset data, try **⋮ > Reload** on the integration first. It re-reads everything and re-applies your settings without removing anything.

Also note: an entity ID is reused unless a **different, still-existing** entity has since taken that name, in which case the new one is created as `…_2` and the old statistics stay attached to the original ID. That's uncommon and generally the result of manual renaming elsewhere — it isn't something a normal remove-and-re-add causes.

---

</details>

<br>

## ❗ Known Limitations / ❔ What's Missing?

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

- **Firmware Dependencies**: API feature availability varies by ISP and firmware builds.
- **WiFi Monitoring & Client Tracking**:
  - **Client Tracking**: No tracking of connected clients.
  - **WiFi Monitoring**: There are no WiFi features.

---

</details>

<br>

## ❌ Removal

To remove the integration from Home Assistant:

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

1. Go to **Settings > Devices & Services**.
2. Find the **ZTE Router 5G Monitor** card and click into it.
3. Click the **three dots** (⋮) next to the gear icon and select **Delete**.
4. Confirm deletion.

> [!NOTE]
>
> This integration's entities and devices are removed when the entry is deleted.
>
> Home Assistant keeps your recorded history and entity customizations independently, so re-adding later picks up much where it left off. If that matters to you, see [why settings and history come back](#-i-deleted-and-re-added-the-integration-for-a-fresh-start---why-did-my-settings-and-history-come-back).

---

</details>

<br>

To fully uninstall (Marketplace / HACS):

<details>

<summary>
&nbsp; &nbsp; ➕ &nbsp; &nbsp; Click to Expand for Details:
</summary><br>

- **Marketplace (Home Assistant 2026.11+):**
  1. Go to **Settings > Marketplace**, open **ZTE Router 5G Monitor**, click the **three dots** (⋮) at the top right, and select **Uninstall** (if the integration is still configured, choose **View integration** or **Delete and uninstall**).
- **HACS (Home Assistant < 2026.11):**
  1. Go to **HACS**, open **ZTE Router 5G Monitor**, click the **three dots** (⋮) at the top right, and select **Remove**.
  2. **Restart** Home Assistant.

---

</details>

<br>

## 📝 Maintenance Status

This is a **personal project**. Support and updates are provided on a **"best-effort"** basis only. While I use this integration daily and aim to keep it functional with the latest Home Assistant releases, I cannot guarantee immediate fixes for issues or compatibility with all router firmware versions.

### 📖 Documentation Accuracy

- This README is updated whenever the integration changes, and is intended to describe the current release accurately.
- Two things can put it out of step: a passage this document missed during a revision, or a Home Assistant screen or setting that has been renamed or moved since it was written.
- If you find either, please [open an issue](https://github.com/PlayFaster/ha-zte-router-5g-monitor/issues). It will be corrected.

---

## 🤝 Contributors & Acknowledgements

- 🙏 **[@Kajkac](https://github.com/Kajkac)** ([`ZTE-MC-Home-assistant-repo`](https://github.com/Kajkac/ZTE-MC-Home-assistant-repo)): Special thanks for pioneering the early Home Assistant integration for ZTE MC-series routers, which provided the foundational basis for this project.

- 🙏 **[@Kees48](https://github.com/Kees48)**: For helping to enable support for the ZTE MC888 Pro via many Diagnostic downloads and rounds of testing.

- 🙏 **[@william-aqn](https://github.com/william-aqn)** ([`huawei_lte_extended`](https://github.com/william-aqn/huawei_lte_extended)): The approach to expanded SMS service functionality, bus events, and inbox management is based on this work.

- 🙏 **[Miononno](https://miononno.it/)**: Foundational community reverse-engineer whose browser inspector scripts and parameter mappings (`goformId` values, Z5g_rsrp and related signal keys, and the AD token derivation md5(md5(wa_inner_version + cr_version) + RD)) opened up the ZTE `goform` interface for the MC-series 5G CPEs.

- 🙏 **[@rosenrot00](https://github.com/rosenrot00)** ([`ha-zte-ng-router`](https://github.com/rosenrot00/ha-zte-ng-router)) & **[@juacas](https://github.com/juacas)** ([`zte_tracker`](https://github.com/juacas/zte_tracker)): For insights into ZTE's `ubus` JSON-RPC and Lua/XML API architectures across broader ZTE router families.

- 🤖 This project was developed with the assistance of AI to ensure code quality and adherence to best practices.

---

## 🔀 Other Options

This integration is specifically optimized as a high-performance, async-native monitor for ZTE 5G CPEs (primarily the **MC7010** and **MC888 Pro**, as well as the MC801, MC888, MC889, MF266, MF286 and MF289 family series).

If ZTE Router 5G Monitor does not work for your specific router model or deployment setup, several excellent alternative Home Assistant integrations exist depending on your hardware type:

- 📶 **[`Kajkac/ZTE-MC-Home-assistant-repo`](https://github.com/Kajkac/ZTE-MC-Home-assistant-repo)** by @Kajkac  
  _Best for:_ ZTE MC801A, MC888, MC889, and G5 Ultra routers. Provides broad signal metrics, data usage, SMS, and Wi-Fi/LAN device tracking.

- ⚡ **[`rosenrot00/ha-zte-ng-router`](https://github.com/rosenrot00/ha-zte-ng-router)** by @rosenrot00  
  _Best for:_ ZTE Next-Gen (NG) 5G CPEs (G5TC, G5TS, G5C, G5 Max). Connects via ZTE's OpenWrt-derived `/ubus/` JSON-RPC API backend.

- 🏠 **[`juacas/zte_tracker`](https://github.com/juacas/zte_tracker)** by @juacas  
  _Best for:_ ZTE Landline Broadband / Fiber ONTs and Mesh Routers (F6640, F6645P, F680, F6600P, H288A, H388X, E2631, etc.). Specialized in Wi-Fi/LAN device tracking and mesh node topology discovery (`topo_lua.lua`).

- 🌐 **[`AldenDana/ha-zte-fibra`](https://github.com/AldenDana/ha-zte-fibra)** by @AldenDana  
  _Best for:_ ISP-provided ZTE Fiber ONTs such as the ZTE FIBRA6S (Orange Spain Livebox 6s). Focuses on device tracking via ZTE's `hiddenData` Lua API.

---

## 📄 License

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

This project is licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.

---

⭐ **Find this useful?** Please consider starring the repository on GitHub — it helps other Home Assistant users discover it.

💬 **Questions or Issues?** Visit the [GitHub repository](https://github.com/PlayFaster/ha-zte-router-5g-monitor).

## 🧩 Other Home Assistant Projects by PlayFaster

| Project | Description |
| :--- | :--- |
| [UniFi Network Monitor](https://github.com/PlayFaster/ha-unifi-network-monitor) | WAN data usage, speedtests, latency, load balancing, and rogue AP alerts for UniFi Gateways |
| [Huawei Router 5G Monitor](https://github.com/PlayFaster/ha-huawei-router-5g-monitor) | 5G/LTE signal stats, data projections, connected clients, and SMS management |
| [ZTE Router 5G Monitor](https://github.com/PlayFaster/ha-zte-router-5g-monitor) | **[THIS REPO]** 5G/LTE signal stats (RSRP, SINR, SNR), data projections, and SMS management for ZTE CPEs |
| [WiFi SSID Monitor](https://github.com/PlayFaster/ha-wifi-ssid-monitor) | Nearby WiFi SSID scanner, rogue AP alerts, and smart-device setup AP detection |
| [Very Dark Black HA Theme](https://github.com/PlayFaster/very-dark-black-ha-theme) | Pure-black / AMOLED dark mode theme with bold accent color variants |
