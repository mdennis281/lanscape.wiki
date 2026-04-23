# LANscape Wiki

LANscape is a Python library for scanning your local network — discovering devices, testing ports, and identifying services.

```bash
pip install lanscape
```

```python
from lanscape import ScanManager, ScanConfig, net_tools

sm = ScanManager()
subnet = net_tools.smart_select_primary_subnet()

config = ScanConfig(subnet=subnet, port_list="medium")
scan = sm.new_scan(config)
sm.wait_until_complete(scan.uid)

for device in scan.results.to_results().devices:
    print(f"{device.ip} - {device.hostname} - Ports: {device.ports}")
```

## 📖 Documentation

| Topic | Description |
|-------|-------------|
| **[Library Overview](Library-Overview)** | Full guide — architecture, presets, and examples |
| **[ScanManager](ScanManager)** | Create, track, and terminate scans |
| **[SubnetScanner](SubnetScanner)** | The scan engine under the hood |
| **[ScannerResults](ScannerResults)** | Export results as structured data or summaries |
| **[Scan Pipeline](Scan-Pipeline)** | Composable stage pipeline — custom stages, progress tracking |
| **[ScanConfig](ScanConfig)** | Configure subnets, ports, threads, and strategies |
| **[PipelineConfig](PipelineConfig)** | Composable pipeline — explicit stage ordering and config |
| **[Sub-Configs](Sub-Configs)** | Fine-tune Ping, ARP, Poke, Port, and Service scanning |
| **[Enums](Enums)** | `ScanType`, `ServiceScanStrategy`, and other enumerations |
| **[Models](Models)** | Pydantic models — `DeviceResult`, `ScanResults`, etc. |
| **[PortManager](PortManager)** | CRUD operations for port lists |
| **[net_tools](net_tools)** | Subnet detection, ARP support, and network helpers |
| **[WebSocket Server](WebSocket-Server)** | Real-time WebSocket API — protocol, actions, events |

---
*Auto-synced from [`docs/library`](https://github.com/mdennis281/LANscape/tree/main/docs/library)*
