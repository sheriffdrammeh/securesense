# SecureSense roadmap

SecureSense is a reference design for a secure connected product, with the EU Cyber Resilience Act as the benchmark.
This roadmap goes from one sensor on a desk to a small fleet that can be provisioned, observed and updated remotely
without anyone touching the devices.

Status markers: **Done** means it is built and can be shown in this repo. **Planned** means it is not built yet.
A phase is only marked Done when its evidence exists.

| Phase | Goal | Status |
|---|---|---|
| 1 | Threat model and honest documentation | Done |
| 2 | Hardware bring-up and sensor reading | Planned |
| 3 | Secure cloud connection and provisioning | Planned |
| 4 | Device health telemetry and alerting | Planned |
| 5 | Signed OTA updates with staged rollout and automatic rollback | Planned |
| 6 | Hardening: Secure Boot, flash encryption, CRA self-assessment | Planned |
| 7 | Linux edge gateway | Planned |

## Phase 1: Threat model and honest documentation

- STRIDE threat model covering the device, the network link and the cloud side.
- Documented which data the device collects, and why (data minimisation).
- README that separates what is built from what is planned.

## Phase 2: Hardware bring-up and sensor reading

- ESP32-S3 with a BME680 sensor (temperature, humidity, pressure, gas resistance) over I2C.
- Firmware in C with ESP-IDF and FreeRTOS: a sensor task, a logging task and a clean separation between driver and application.
- Own I2C driver for the BME680, with the register map and compensation formulas taken from the datasheet.
- Structured log output over the serial console (UART), used for all debugging on the bench.

**Evidence:** sensor values on the serial console that match a reference thermometer within the datasheet tolerance;
a short write-up of one bug found with a logic analyser or the serial console.

## Phase 3: Secure cloud connection and provisioning

- Cloud infrastructure in Terraform: AWS IoT Core thing types, policies, rules and storage.
- One X.509 certificate and one least-privilege IoT policy per device. A device can only publish to its own topics.
- A provisioning script that takes a new device from first boot to connected, without copying secrets by hand.
- MQTT over mutual TLS. Reconnect with exponential backoff and jitter.
- Store and forward: readings are buffered on the device while offline and sent in order when the connection returns.
- At least three devices, so fleet behaviour can be shown rather than described.

**Evidence:** a new board provisioned with one command; a test that cuts Wi-Fi for 30 minutes and shows that no
readings were lost; a policy test that shows device A cannot publish as device B.

## Phase 4: Device health telemetry and alerting

- Every device reports its own health next to the sensor data: firmware version, uptime, reset reason, free heap,
  minimum free heap, Wi-Fi signal strength (RSSI), reconnect count and buffer fill level.
- Heartbeat with a fixed interval. A missing heartbeat is treated as a signal, not as silence.
- Alerts designed for degradation, not only for failure: for example a falling minimum heap, a rising reconnect count
  or a buffer that fills faster than it drains.
- Dashboards in Grafana (or CloudWatch) per device and for the whole fleet.
- Remote debugging: a command over MQTT that makes a device upload its recent log buffer.

**Evidence:** a documented list of what is measured and why; an alert that fired on a deliberately degraded device
before it stopped sending data; a log retrieved remotely from a device that was not connected to a computer.

## Phase 5: Signed OTA updates with staged rollout and automatic rollback

- Firmware built in CI (GitHub Actions) from a tagged commit, with a reproducible version string.
- Firmware images signed in CI. Devices reject unsigned or tampered images.
- Updates delivered with AWS IoT Jobs.
- Staged rollout: one canary device first, then the rest of the fleet only if the canary reports healthy.
- Health check after boot: a new image must connect and report healthy within a time limit, otherwise the device
  rolls back to the previous image (ESP-IDF app rollback). Anti-rollback prevents downgrades to vulnerable versions.

**Evidence:** a recorded demo where a deliberately broken release reaches the canary, fails its health check, rolls back
by itself and stops the rollout before it reaches the other devices.

## Phase 6: Hardening and CRA self-assessment

- Secure Boot v2 and flash encryption in release mode; JTAG and the serial download mode disabled in production builds.
- Secrets never in the firmware image or in git.
- Vulnerability handling: a dependency list (SBOM) for each release and a documented way to report security issues.
- A self-assessment against CRA Annex I with the CRA Gap Analyzer, using this repo as evidence.

**Evidence:** the CRA Gap Analyzer report before and after hardening, with every remaining gap listed.

## Phase 7: Linux edge gateway

- A Raspberry Pi as a local gateway for the sensors, running Linux with a systemd service for the gateway software.
- A/B image updates with Mender or RAUC, with rollback when the new image fails its health check.
- Metrics from the gateway with Prometheus node exporter.
- Behaviour on restrictive networks: an outbound-only connection through a proxy, and long offline periods.

**Evidence:** a gateway update that fails, rolls back and reports why.
