# Task list

Below is an example of task list content:

```json
[
  {
    "id": "TASK-001",
    "plc_path": "SecopMapFromPlc.sec_node.tcp.server_ip",
    "message": "Configure SEC node TCP server IP."
  },
  {
    "id": "TASK-002",
    "plc_path": "SecopMapFromPlc.heatswitch.value",
    "message": "Configure automatic enum PLC-to-SECoP value mapping for module heatswitch (missing x-plc.value.enum_tag)."
  },
  {
    "id": "TASK-003",
    "plc_path": "SecopMapFromPlc.mf.value",
    "message": "Configure automatic PLC-to-SECoP value mapping for module mf (missing x-plc.value.read_expr)."
  },
  {
    "id": "TASK-004",
    "plc_path": "SecopMapFromPlc.currentsp.value",
    "message": "Configure automatic PLC-to-SECoP value mapping for module currentsp (missing x-plc.value.read_expr)."
  }
]