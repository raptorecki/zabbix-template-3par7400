# Zabbix Template for HP 3PAR 7400 Storage Array (SNMP)

This is a Zabbix template for monitoring **HP 3PAR 7400** storage arrays. The template leverages both standard MIB-2 and HP 3PAR enterprise-specific MIB (`.1.3.6.1.4.1.12925.*`) for comprehensive monitoring via SNMPv2c.

## Features

### 1. HP 3PAR Alert System (Enterprise MIB)
* **Alert Monitoring:** Real-time monitoring of HP 3PAR alert table (OID: `1.3.6.1.4.1.12925.1.7`).
    * **Alert Severity:** Fatal, Critical, Major, Minor, Degraded, Info, Debug levels.
    * **Alert Details:** Component affected, node ID, timestamp, message code, and state.
    * **Alert State Tracking:** New, Acknowledged, Fixed, Removed, Autofixed states.
    * **System Serial Number:** Automatic inventory population from HP 3PAR MIB.
* **Automated Alerting:**
    * **Disaster** priority for Fatal alerts (severity = 0).
    * **High** priority for Critical alerts (severity = 1).
    * **Average** priority for Major alerts (severity = 2).
* **Note:** Alert table is typically empty as entries are deleted after SNMP trap transmission. Consider configuring SNMP trap reception for real-time notifications.

### 2. System Information
* **Device Inventory:**
    * **System Description:** Hardware and OS version information.
    * **System Name & Location:** SNMP-configured device identification.
    * **System Uptime:** Tracks uptime with automatic reboot detection.
    * **Contact Information:** Administrative contact details.

### 3. Network Performance (Auto-Discovery)
* **Network Interfaces:** Auto-discovery of all physical and logical interfaces (e.g., `eth0`, `lo0`) via standard `IF-MIB`.
    * **Traffic Statistics:** Inbound/Outbound packet counters.
    * **Error Monitoring:** Inbound/Outbound errors and discards with alerting.
    * **Status Tracking:** Administrative and operational status monitoring.
    * **Interface Details:** Type, speed, MAC address, and description.
* **Graphs:** Per-interface traffic and error/discard visualization.

### 4. Network Protocol Statistics
* **TCP Metrics:**
    * Active/passive connection opens and failures.
    * Established connections and resets.
    * Segment transmission and retransmission with high-rate alerting.
    * Inbound/outbound traffic and error counters.
* **UDP Metrics:**
    * Datagrams received and sent.
    * Port unreachable and error statistics with alerting.
* **ICMP Metrics:**
    * Message counters (echo requests/replies).
    * Error tracking for sent and received messages.
    * Destination unreachable statistics.

### 5. Connectivity & Availability
* **ICMP Ping Monitoring:**
    * Availability checks with unavailability alerting.
    * Response time monitoring with high latency detection.
    * Packet loss tracking with threshold-based alerts.

### 6. SNMP Agent Health
* **SNMP Statistics:**
    * Packet reception counters.
    * Authentication failure detection and alerting.
    * ASN.1 parsing error tracking.

## Requirements

1.  **Zabbix Version:** 6.0 or newer (Template uses UUIDv4 strict format).
2.  **SNMP:** SNMPv2c must be enabled on the HP 3PAR 7400 management interface.
3.  **View Access:** The SNMP community must have access to both:
    * Standard MIB-2 tree (`1.3.6.1.2.1`)
    * HP 3PAR enterprise OID tree (`1.3.6.1.4.1.12925`)
4.  **HP 3PAR MIB (Optional):** For proper OID name resolution, load `ThreeParMIB.mib` (available in `source/3par.mib`) on your Zabbix server. The template will work without this, but OIDs will display as numeric.

## Macros & Thresholds

| Macro | Default | Description |
| :--- | :--- | :--- |
| `{$SNMP_COMMUNITY}` | public | SNMP Community String. |
| `{$ICMP_RESPONSE_TIME_WARN}` | 0.5 | Warning threshold (seconds) for ICMP response time. |
| `{$ICMP_LOSS_WARN}` | 20 | Warning threshold (%) for ICMP packet loss. |
| `{$IF_ERRORS_WARN}` | 5 | Warning threshold (errors/sec) for interface errors. |
| `{$IF_DISCARDS_WARN}` | 10 | Warning threshold (discards/sec) for interface discards. |

## Triggers (Alerts)

### HP 3PAR Alert System
* **Fatal alert detected:** Disaster priority when HP 3PAR reports a fatal alert (severity = 0). Error occurred but too late to take action.
* **Critical alert detected:** High priority when HP 3PAR reports a critical alert (severity = 1). Immediate action needed, broad scope.
* **Major alert detected:** Average priority when HP 3PAR reports a major alert (severity = 2). Action is needed, serious situation.

### System Health
* **System has been restarted:** Triggers if system uptime is less than 10 minutes (Warning).
* **Host is unavailable via ICMP:** High priority alert when ICMP ping fails.

### Network Availability & Performance
* **High ICMP ping response time:** Warning when response time exceeds `{$ICMP_RESPONSE_TIME_WARN}` seconds (default: 500ms).
* **High ICMP packet loss:** Warning when packet loss exceeds `{$ICMP_LOSS_WARN}` percent (default: 20%).

### Protocol-Level Issues
* **High TCP retransmission rate:** Warning when TCP retransmissions exceed 100 segments/second, indicating network congestion or reliability issues.
* **High UDP errors rate:** Warning when UDP errors exceed 10/second.
* **SNMP authentication failures detected:** Warning when SNMP auth failures exceed 5/second, indicating potential security issues or misconfiguration.

### Interface Status (Per Discovered Interface)
* **Interface {#IFNAME} is down:** Average priority alert when interface operational status is down but administrative status is up.
* **Interface {#IFNAME} has high inbound error rate:** Warning when inbound errors exceed `{$IF_ERRORS_WARN}` per second.
* **Interface {#IFNAME} has high inbound discard rate:** Warning when inbound discards exceed `{$IF_DISCARDS_WARN}` per second.
* **Interface {#IFNAME} has high outbound error rate:** Warning when outbound errors exceed `{$IF_ERRORS_WARN}` per second.
* **Interface {#IFNAME} has high outbound discard rate:** Warning when outbound discards exceed `{$IF_DISCARDS_WARN}` per second.

## Installation

1.  Download the `zabbix-template-3par7400-snmp.yaml` file.
2.  Log in to your Zabbix Frontend.
3.  Go to **Configuration** > **Templates**.
4.  Click **Import** in the top right corner.
5.  Select the YAML file and click **Import**.
6.  Create a new **Host** for your HP 3PAR 7400 array:
    * Set the host IP address to the 3PAR management IP.
    * Add an **SNMP Interface** (Port 161, SNMPv2c).
    * Set the **SNMP Community** macro (`{$SNMP_COMMUNITY}`) or use default.
7.  Link the template `HP 3PAR 7400 Storage Array` to the host.
8.  Wait for discovery rules to run (default frequency is 1 hour).

## Template Files

* **zabbix-template-3par7400-snmp.yaml** - YAML format (recommended for Zabbix 6.0+)

## Statistics

* **Total Items:** 44 base items (including 9 HP 3PAR alert system items) + 14 item prototypes per discovered interface
* **Total Triggers:** 10 base triggers (including 3 HP 3PAR alert triggers) + 5 trigger prototypes per interface
* **Discovery Rules:** 1 (Network interfaces, runs every hour)
* **Graphs:** 2 graph prototypes per interface (Traffic, Errors/Discards)
* **Value Maps:** 5 (Interface Admin/Operational Status, IP Forwarding, HP 3PAR Alert Severity, HP 3PAR Alert State)

## Tested Environment

* **Device:** HP 3PAR 7400 Storage Array
* **OS Version:** InForm OS 3.2.2 (MU6)
* **SNMP Version:** SNMPv2c
* **Zabbix Version:** 6.0+

## Notes

* **HP 3PAR Enterprise MIB:** This template includes HP 3PAR-specific enterprise OIDs (`.1.3.6.1.4.1.12925.*`) for alert system monitoring.
* **SNMP Trap Notifications:** The HP 3PAR alert table is typically empty as entries are deleted after sending SNMP traps. For real-time alert notifications:
    * Configure SNMP trap reception in Zabbix
    * Monitor for `alertNotify` traps (OID: `1.3.6.1.4.1.12925.1.8`)
    * See HP 3PAR documentation for trap configuration
* **Alert Notification Variables:** SNMP trap notifications include: component, details, nodeID, severity, timeOccurred, id, messageCode, state, and serialNumber.
* **Counter-Based Metrics:** All counter-based metrics use "Change per second" preprocessing for accurate rate calculations.
* **Update Intervals:**
    * HP 3PAR alert monitoring: 1 minute
    * Interface discovery: Every hour (default)
    * System information: Every hour
    * Performance metrics: 1-5 minutes depending on metric type

## Version History

**2.0** - HP 3PAR Enterprise MIB Support (2025-12-10)
* Added HP 3PAR alert system monitoring (Enterprise OID: `1.3.6.1.4.1.12925.1.7`)
* Added 9 HP 3PAR-specific monitoring items (alert severity, component, details, state, etc.)
* Added 3 new triggers for Fatal/Critical/Major alerts from HP 3PAR
* Added HP 3PAR system serial number with inventory integration
* Added 2 new value maps for alert severity and state
* Updated documentation with SNMP trap configuration guidance

**1.0** - Initial release (2025-12-09)
* Standard MIB-2 monitoring (System, Network, TCP/UDP/ICMP, SNMP agent)
* Network interface auto-discovery
* Comprehensive alerting for network and protocol issues

## License

This template is provided as-is for monitoring HP 3PAR storage arrays in production environments.
