# SECoP PLC Code Generator — Business Rules

This document defines the validation rules applied by the SECoP PLC Code Generator.
Each rule corresponds directly to validation logic implemented in the code.  
Each documented case corresponds to one validation finding.

- ERROR findings stop code generation  
- WARNING findings indicate missing PLC implementation  

---

## A. Node-level rules

### R-NODE-001 — Node must contain modules

#### Case — modules is empty
- Severity: ERROR  
- Applies to: Root  
- Condition: modules is empty  
- Message: Node must contain at least one module  
- Path: `$.modules`  

---

### R-NODE-002 — UDP discovery reply size

#### Case — equipment_id, firmware and description too long
- Severity: ERROR  
- Applies to: Root  
- Condition: the combined length of equipment_id, firmware and description (JSON-encoded) exceeds 430 bytes, so that the UDP discovery reply does not fit in 508 bytes  
- Message: The combined length of equipment_id, firmware and description must not exceed 430 bytes (UDP discovery reply)  
- Path: `$`  

---

## B. Module-level rules

### R-MOD-001 — interface_classes must contain exactly one class

#### Case — interface_classes not a list or wrong size
- Severity: ERROR  
- Condition: interface_classes is not a list or does not contain exactly one element  
- Message: interface_classes must be a list with exactly one element  
- Path: `$.modules.<module>.interface_classes`  

#### Case — invalid interface class value
- Severity: ERROR  
- Condition: interface_classes contains a value different from Readable, Writable or Drivable  
- Message: Invalid interface class  
- Path: `$.modules.<module>.interface_classes`  

---

### R-MOD-002 — Unsupported features and offset

#### Case — unsupported feature
- Severity: ERROR  
- Condition: features contains values different from "HasOffset"  
- Message: Unsupported feature(s) found in module.features  
- Path: `$.modules.<module>.features`  

#### Case — HasOffset used
- Severity: ERROR  
- Condition: features contains "HasOffset"  
- Message: features includes 'HasOffset', but this PLC SEC node does not implement protocol-level offset handling  
- Path: `$.modules.<module>.features`  

#### Case — offset accessible defined
- Severity: ERROR  
- Condition: accessible "offset" is defined  
- Message: Module defines 'offset', but this PLC SEC node does not implement the offset accessible  
- Path: `$.modules.<module>.accessibles.offset`  

---

## C. Class-level rules

### R-CLS-001 — Readable modules must define required accessibles

#### Case — missing value/status/pollinterval
- Severity: ERROR  
- Condition: module is Readable and does not define one or more of value, status or pollinterval  
- Message: Readable modules must define value, status and pollinterval  
- Path: `$.modules.<module>.accessibles`  

---

### R-CLS-002 — Writable modules must define target

#### Case — missing target
- Severity: ERROR  
- Condition: module is Writable and target is not defined  
- Message: Writable modules must define target  
- Path: `$.modules.<module>.accessibles.target`  

---

### R-CLS-003 — Drivable modules must define stop

#### Case — missing stop
- Severity: ERROR  
- Condition: module is Drivable and stop is not defined  
- Message: Drivable modules must define stop  
- Path: `$.modules.<module>.accessibles.stop`  

---

### R-CLS-004 — Forbidden accessibles by class

#### Case — accessible not allowed
- Severity: ERROR  
- Condition: accessible is not allowed for the module interface class  
- Message: Accessible not allowed or implemented on current PLC SEC node for interface class  
- Path: `$.modules.<module>.accessibles.<acc>`  

---

## D. Accessible rules

### R-ACC-001 — Custom command accessibles

#### Case — custom command defined
- Severity: WARNING  
- Condition: an accessible name starts with '_' and has type command  
- Message: Custom command accessible is not generated automatically; manual PLC implementation will be required  
- Path: `$.modules.<module>.accessibles.<acc>`  

---

### R-ACC-002 — Members structure must match type

#### Case — enum with invalid members
- Severity: ERROR  
- Condition: type is enum and members is not a dictionary  
- Message: Invalid datainfo.members for type 'enum' (must be a dict)  
- Path: `$.modules.<module>.accessibles.<acc>.datainfo.members`  

#### Case — tuple with invalid members
- Severity: ERROR  
- Condition: type is tuple and members is not a list  
- Message: Invalid datainfo.members for type 'tuple' (must be a list)  
- Path: `$.modules.<module>.accessibles.<acc>.datainfo.members`  

#### Case — array with invalid members
- Severity: ERROR  
- Condition: type is array and members is not a dict  
- Message: Invalid datainfo.members for type 'array' (must be a dict)  
- Path: `$.modules.<module>.accessibles.<acc>.datainfo.members`  

---

### R-ACC-003 — Numeric range must be valid

#### Case — min greater or equal to max
- Severity: ERROR  
- Condition: min is greater than or equal to max  
- Message: Invalid numeric range: min must be less than max  
- Path: `$.modules.<module>.accessibles.<acc>.datainfo`  

---

### R-ACC-003B — min and max must be defined together

#### Case — min defined but max missing
- Severity: ERROR  
- Condition: min is defined but max is missing  
- Message: min is configured but max is missing  
- Path: `$.modules.<module>.accessibles.<acc>.datainfo`  

#### Case — max defined but min missing
- Severity: ERROR  
- Condition: max is defined but min is missing  
- Message: max is configured but min is missing  
- Path: `$.modules.<module>.accessibles.<acc>.datainfo`  

---

### R-ACC-004 — Range restriction parameters must be within target range

Applies to: `target_limits` (both scalar and v2.0 tuple format), `target_min`, `target_max`.

#### Case — target_limits scalar: min below target min
- Severity: ERROR  
- Condition: target_limits.min is below target.min  
- Message: target_limits.min must be >= target.min  
- Path: `$.modules.<module>.accessibles.target_limits.datainfo`  

#### Case — target_limits scalar: max above target max
- Severity: ERROR  
- Condition: target_limits.max is above target.max  
- Message: target_limits.max must be <= target.max  
- Path: `$.modules.<module>.accessibles.target_limits.datainfo`  

#### Case — target_limits tuple: member min/max out of target range
- Severity: ERROR  
- Condition: a target_limits tuple member's min is below target.min, or its max is above target.max  
- Message: target_limits tuple member[i].min must be >= target.min / member[i].max must be <= target.max  
- Path: `$.modules.<module>.accessibles.target_limits.datainfo.members[i].min` / `.max`  

#### Case — target_min bounds outside target range
- Severity: ERROR  
- Condition: target_min.datainfo.min < target.datainfo.min, or target_min.datainfo.max > target.datainfo.max  
- Message: target_min.datainfo.min must be >= target.datainfo.min / target_min.datainfo.max must be <= target.datainfo.max  
- Path: `$.modules.<module>.accessibles.target_min.datainfo.min` / `.max`  

#### Case — target_max bounds outside target range
- Severity: ERROR  
- Condition: target_max.datainfo.min < target.datainfo.min, or target_max.datainfo.max > target.datainfo.max  
- Message: target_max.datainfo.min must be >= target.datainfo.min / target_max.datainfo.max must be <= target.datainfo.max  
- Path: `$.modules.<module>.accessibles.target_max.datainfo.min` / `.max`  

---

### R-ACC-005 — string requires maxchars

#### Case — missing or invalid maxchars
- Severity: ERROR  
- Condition: type is string and maxchars is missing or not positive  
- Message: On PLC SEC node, maxchars must be defined and greater than zero for string  
- Path: `$.modules.<module>.accessibles.<acc>.datainfo.maxchars`  

---

### R-ACC-006 — array requires maxlen

#### Case — missing or invalid maxlen
- Severity: ERROR  
- Condition: type is array and maxlen is missing or not positive  
- Message: maxlen must be defined and greater than zero for array  
- Path: `$.modules.<module>.accessibles.<acc>.datainfo.maxlen`  

---

### R-ACC-007 — Readonly policy

#### Case — command marked readonly
- Severity: ERROR  
- Condition: accessible type is command and readonly is true  
- Message: The 'readonly' property must not be true for command accessibles  
- Path: `$.modules.<module>.accessibles.<acc>.readonly`  

#### Case — target marked readonly
- Severity: ERROR  
- Condition: accessible is `target` and readonly is true  
- Message: Accessible 'target' must have readonly=false in this PLC SEC node configuration  
- Path: `$.modules.<module>.accessibles.<acc>.readonly`  

#### Case — invalid readonly usage
- Severity: ERROR  
- Condition: accessible is not command and readonly=false is used on an accessible other than `target`, `target_limits`, `target_min`, `target_max` or `pollinterval`  
- Message: Current PLC SEC node implements readonly=false only for: target, and target_limits / target_min / target_max / pollinterval (which also accept readonly=true)  
- Path: `$.modules.<module>.accessibles.<acc>.readonly`  

> **Note:** `target_limits`, `target_min`, `target_max` and `pollinterval` accept both `readonly=true` and `readonly=false`. For limit accessibles, `readonly=true` means the limit is PLC-driven (mapped each CPU cycle from a PLC expression); `readonly=false` means the SECoP client can change the limit value.

---

### R-ACC-008 — target type must match value

#### Case — mismatch between target and value types
- Severity: ERROR  
- Condition: target.datainfo.type does not match value.datainfo.type  
- Message: target.datainfo.type must match value.datainfo.type  
- Path: `$.modules.<module>.accessibles.target.datainfo.type`  

#### Case — string maxchars mismatch between target and value
- Severity: ERROR  
- Condition: value and target are both string type but their maxchars differ  
- Message: target.datainfo.maxchars must match value.datainfo.maxchars  
- Path: `$.modules.<module>.accessibles.target.datainfo.maxchars`  

#### Case — target_limits tuple member type mismatch
- Severity: ERROR  
- Condition: a target_limits tuple member type does not match value.datainfo.type  
- Message: target_limits tuple member[i].type must match value.datainfo.type  
- Path: `$.modules.<module>.accessibles.target_limits.datainfo.members[i].type`  

#### Case — target_limits scalar type mismatch
- Severity: ERROR  
- Condition: target_limits scalar datainfo.type does not match value.datainfo.type  
- Message: target_limits.datainfo.type must match value.datainfo.type  
- Path: `$.modules.<module>.accessibles.target_limits.datainfo.type`  

---

### R-ACC-009 — bool type forbidden

#### Case — bool used
- Severity: ERROR  
- Condition: datainfo.type is bool  
- Message: Use enum instead of bool with explicit mapping (0/1)  
- Path: `$.modules.<module>.accessibles.<acc>.datainfo.type`  

---

### R-ACC-010 — command structure invalid

#### Case — invalid command datainfo
- Severity: ERROR  
- Condition: command datainfo is incorrectly defined  
- Message: Invalid command datainfo structure  
- Path: `$.modules.<module>.accessibles.<acc>.datainfo`  

---

### R-ACC-011 — Value type requires manual implementation

#### Case — array or tuple value type
- Severity: WARNING  
- Condition: accessibles.value.datainfo.type is 'array' or 'tuple'  
- Message: value.datainfo.type has an open-ended internal structure. Automatic PLC value mapping cannot be generated for this type. The generator will emit task markers where manual implementation is required.  
- Path: `$.modules.<module>.accessibles.value.datainfo.type`  

---

### R-ACC-012 — target_limits and target_min/target_max are mutually exclusive

#### Case — both forms of range restriction present
- Severity: ERROR  
- Condition: target_limits and at least one of target_min / target_max are defined on the same module  
- Message: target_limits and target_min/target_max are mutually exclusive. Use either target_limits (tuple) or individual target_min/target_max, not both.  
- Path: `$.modules.<module>.accessibles`  

---

### R-ACC-013 — Range restriction only allowed for numeric target

#### Case — range restriction on non-numeric target
- Severity: ERROR  
- Condition: target_min, target_max or target_limits is present but target.datainfo.type is not 'double' or 'int'  
- Message: '\<acc\>' is only allowed when target.datainfo.type is a numeric scalar ('double' or 'int')  
- Path: `$.modules.<module>.accessibles.<acc>`  

---

### R-ACC-014 — Range restriction requires target to have min/max defined

#### Case — target range not defined
- Severity: ERROR  
- Condition: target_min, target_max or target_limits is present but target.datainfo.min or target.datainfo.max is missing  
- Message: target.datainfo.min and target.datainfo.max must be configured when using range restriction parameters  
- Path: `$.modules.<module>.accessibles.target.datainfo`  

---

## E. Status rules

### R-STAT-001 — Invalid status structure

#### Case — incorrect tuple structure
- Severity: ERROR  
- Condition: status is not a tuple(enum, string)  
- Message: status must be tuple(enum, string)  
- Path: `$.modules.<module>.accessibles.status`  

---

### R-STAT-002 — Missing required status codes

#### Case — missing IDLE/WARN/ERROR
- Severity: ERROR  
- Condition: required status codes IDLE (100), WARN (200) or ERROR (400) are missing  
- Message: status enum must contain required SECoP codes  
- Path: `$.modules.<module>.accessibles.status`  

---

### R-STAT-003 — BUSY misuse

#### Case — BUSY used incorrectly
- Severity: ERROR  
- Condition: BUSY used in non-Drivable module  
- Message: BUSY only allowed for Drivable modules  
- Path: `$.modules.<module>.accessibles.status`  

---

### R-STAT-004 — DISABLED misuse

#### Case — invalid DISABLED value
- Severity: ERROR  
- Condition: DISABLED does not have value 0  
- Message: DISABLED must have value 0  
- Path: `$.modules.<module>.accessibles.status`  

---

### R-STAT-005 — Extra members

#### Case — additional status codes
- Severity: WARNING  
- Condition: additional status codes defined beyond the standard set  
- Message: Additional status members detected  
- Path: `$.modules.<module>.accessibles.status`  

---

## F. DataInfo rules

### R-DI-001 — Unsupported or unknown type

#### Case — type not supported by the generator
- Severity: ERROR  
- Condition: datainfo.type is defined by SECoP but not supported by the current generator (scaled, bool, blob, struct, matrix)  
- Message: datainfo.type is defined by SECoP but not supported by the current PLC SEC node generator  
- Path: `$.modules.<module>.accessibles.<acc>.datainfo.type`  

#### Case — type unknown to SECoP protocol
- Severity: ERROR  
- Condition: datainfo.type is not defined by the SECoP protocol  
- Message: datainfo.type is not defined by the SECoP protocol  
- Path: `$.modules.<module>.accessibles.<acc>.datainfo.type`  

---

### R-DI-002 — Field coherence

#### Case — invalid field usage
- Severity: ERROR  
- Condition: datainfo fields used with an incompatible type  
- Message: Invalid datainfo field for given type  
- Path: `$.modules.<module>.accessibles.<acc>.datainfo`  

---

## G. PLC / x-plc rules

### R-PLC-001 — x-plc standard blocks must refer to existing accessibles

#### Case — x-plc section without matching SECoP accessible
- Severity: ERROR  
- Condition: x-plc.value, x-plc.status, x-plc.target or x-plc.clear_errors is present but the corresponding SECoP accessible does not exist  
- Message: x-plc.\<key\> is present but the SECoP accessible is missing  
- Path: `$.modules.<module>.x-plc.<key>`  

---

### R-PLC-002 — SEC node strings length

#### Case — equipment_id or firmware too long
- Severity: ERROR  
- Condition: equipment_id or firmware (JSON-encoded) is longer than 80 characters (PLC STRING)  
- Message: The field \<field\> must not exceed 80 characters (PLC STRING)  
- Path: `$.equipment_id` or `$.firmware`  

---

### R-PLC-010 — Node x-plc configuration

#### Case — tcp missing
- Severity: WARNING  
- Condition: x-plc.tcp block is not configured  
- Message: The field x-plc.tcp is not configured  
- Path: `$.x-plc.tcp`  

#### Case — server_ip missing
- Severity: WARNING  
- Condition: x-plc.tcp.server_ip is not configured  
- Message: The field x-plc.tcp.server_ip is not configured  
- Path: `$.x-plc.tcp.server_ip`  

#### Case — server_port missing
- Severity: WARNING  
- Condition: x-plc.tcp.server_port is not configured  
- Message: The field x-plc.tcp.server_port is not configured  
- Path: `$.x-plc.tcp.server_port`  

#### Case — interface_healthy_tag missing
- Severity: WARNING  
- Condition: x-plc.tcp.interface_healthy_tag is not configured  
- Message: The field x-plc.tcp.interface_healthy_tag is not configured  
- Path: `$.x-plc.tcp.interface_healthy_tag`  

#### Case — plc_timestamp_tag missing
- Severity: WARNING  
- Condition: x-plc.plc_timestamp_tag is not configured  
- Message: The field x-plc.plc_timestamp_tag is not configured  
- Path: `$.x-plc.plc_timestamp_tag`  

---

### R-PLC-020 — Module timestamp missing

#### Case — timestamp_tag missing
- Severity: WARNING  
- Condition: x-plc.timestamp_tag is not configured for a module  
- Message: The field x-plc.timestamp_tag is not configured  
- Path: `$.modules.<module>.x-plc.timestamp_tag`  

---

### R-PLC-021 — hw_error fields should be configured

#### Case — hw_error_expr missing
- Severity: WARNING  
- Condition: x-plc.status exists but hw_error_expr is not configured  
- Message: The field x-plc.status.hw_error_expr is not configured  
- Path: `$.modules.<module>.x-plc.status.hw_error_expr`  

#### Case — hw_error_description missing
- Severity: WARNING  
- Condition: x-plc.status exists but hw_error_description is not configured  
- Message: The field x-plc.status.hw_error_description is not configured  
- Path: `$.modules.<module>.x-plc.status.hw_error_description`  

---

### R-PLC-021A — hw_error fields must be configured together

#### Case — hw_error_expr present without description
- Severity: ERROR  
- Condition: hw_error_expr is configured but hw_error_description is missing  
- Message: x-plc.status.hw_error_expr is configured, so hw_error_description must also be configured  
- Path: `$.modules.<module>.x-plc.status.hw_error_description`  

#### Case — hw_error_description present without expr
- Severity: ERROR  
- Condition: hw_error_description is configured but hw_error_expr is missing  
- Message: x-plc.status.hw_error_description is configured, so hw_error_expr must also be configured  
- Path: `$.modules.<module>.x-plc.status.hw_error_expr`  

---

### R-PLC-021B — comm_error fields should be configured together

#### Case — comm_error_expr present without description
- Severity: WARNING  
- Condition: comm_error_expr is configured but comm_error_description is missing  
- Message: x-plc.status.comm_error_expr is configured, but comm_error_description is missing  
- Path: `$.modules.<module>.x-plc.status.comm_error_description`  

#### Case — comm_error_description present without expr
- Severity: WARNING  
- Condition: comm_error_description is configured but comm_error_expr is missing  
- Message: x-plc.status.comm_error_description is configured, but comm_error_expr is missing  
- Path: `$.modules.<module>.x-plc.status.comm_error_expr`  

---

### R-PLC-021C — comm_error fields must be configured together

#### Case — comm_error_expr present without description
- Severity: ERROR  
- Condition: comm_error_expr is configured but comm_error_description is missing  
- Message: x-plc.status.comm_error_expr is configured, so comm_error_description must also be configured  
- Path: `$.modules.<module>.x-plc.status.comm_error_description`  

#### Case — comm_error_description present without expr
- Severity: ERROR  
- Condition: comm_error_description is configured but comm_error_expr is missing  
- Message: x-plc.status.comm_error_description is configured, so comm_error_expr must also be configured  
- Path: `$.modules.<module>.x-plc.status.comm_error_expr`  

---

### R-PLC-022 — disabled fields must not appear without DISABLED status code

#### Case — disabled_* present but DISABLED:0 missing from status enum
- Severity: ERROR  
- Condition: x-plc.status.disabled_expr or disabled_description is present, but the status enum does not contain DISABLED:0  
- Message: x-plc.status.disabled_* is present but status enum does not contain DISABLED:0  
- Path: `$.modules.<module>.x-plc.status`  

---

### R-PLC-023 — disabled fields must be configured together

When the status enum contains DISABLED:0, both `disabled_expr` and `disabled_description` may be left absent (the disabled branch is simply not generated). If only one is configured, it is a contradiction.

#### Case — partial disabled configuration
- Severity: ERROR  
- Condition: status enum contains DISABLED:0 and exactly one of disabled_expr / disabled_description is configured  
- Message: disabled_expr and disabled_description must be configured together (both present or both absent)  
- Path: `$.modules.<module>.x-plc.status.disabled_expr` or `.disabled_description`  

---

### R-PLC-024 — reach fields only allowed for Drivable modules

#### Case — reach_timeout_s on non-Drivable
- Severity: ERROR  
- Condition: x-plc.target.reach_timeout_s is present and module is not Drivable  
- Message: x-plc.target.reach_timeout_s is only allowed for Drivable modules  
- Path: `$.modules.<module>.x-plc.target.reach_timeout_s`  

#### Case — reach_abs_tolerance_expr on non-Drivable
- Severity: ERROR  
- Condition: x-plc.target.reach_abs_tolerance_expr is present and module is not Drivable  
- Message: x-plc.target.reach_abs_tolerance_expr is only allowed for Drivable modules  
- Path: `$.modules.<module>.x-plc.target.reach_abs_tolerance_expr`  

#### Case — reach_abs_tolerance_expr on non-numeric target
- Severity: ERROR  
- Condition: x-plc.target.reach_abs_tolerance_expr is present but target type is not numeric  
- Message: x-plc.target.reach_abs_tolerance_expr is only allowed for Drivable modules with numeric target type ('double' or 'int')  
- Path: `$.modules.<module>.x-plc.target.reach_abs_tolerance_expr`  

---

### R-PLC-025 — reach fields should be configured for Drivable modules

#### Case — reach_timeout_s missing
- Severity: WARNING  
- Condition: module is Drivable and x-plc.target.reach_timeout_s is not configured  
- Message: The field x-plc.target.reach_timeout_s is not configured  
- Path: `$.modules.<module>.x-plc.target.reach_timeout_s`  

#### Case — reach_abs_tolerance_expr missing for numeric target
- Severity: WARNING  
- Condition: module is Drivable with numeric target and x-plc.target.reach_abs_tolerance_expr is not configured  
- Message: The field x-plc.target.reach_abs_tolerance_expr is not configured  
- Path: `$.modules.<module>.x-plc.target.reach_abs_tolerance_expr`  

---

### R-PLC-026 — change_possible_expr should be configured

#### Case — change_possible_expr missing
- Severity: WARNING  
- Condition: x-plc.target exists but change_possible_expr is not configured  
- Message: The field x-plc.target.change_possible_expr is not configured  
- Path: `$.modules.<module>.x-plc.target.change_possible_expr`  

---

### R-PLC-027 — PLC limit expression required for readonly limits

#### Case — limit_min_expr missing for readonly target_min
- Severity: WARNING  
- Condition: target_min has readonly=true but x-plc.target.limit_min_expr is not configured  
- Message: target_min has readonly=true but x-plc.target.limit_min_expr is not configured  
- Path: `$.modules.<module>.x-plc.target.limit_min_expr`  

#### Case — limit_max_expr missing for readonly target_max
- Severity: WARNING  
- Condition: target_max has readonly=true but x-plc.target.limit_max_expr is not configured  
- Message: target_max has readonly=true but x-plc.target.limit_max_expr is not configured  
- Path: `$.modules.<module>.x-plc.target.limit_max_expr`  

#### Case — limit_min_expr missing for readonly target_limits
- Severity: WARNING  
- Condition: target_limits has readonly=true but x-plc.target.limit_min_expr is not configured  
- Message: target_limits has readonly=true but x-plc.target.limit_min_expr is not configured  
- Path: `$.modules.<module>.x-plc.target.limit_min_expr`  

#### Case — limit_max_expr missing for readonly target_limits
- Severity: WARNING  
- Condition: target_limits has readonly=true but x-plc.target.limit_max_expr is not configured  
- Message: target_limits has readonly=true but x-plc.target.limit_max_expr is not configured  
- Path: `$.modules.<module>.x-plc.target.limit_max_expr`  

---

### R-PLC-028 — PLC limit expression must not be configured for client-writable limits

#### Case — limit_min_expr configured for non-readonly target_min
- Severity: ERROR  
- Condition: target_min has readonly=false but x-plc.target.limit_min_expr is configured  
- Message: x-plc.target.limit_min_expr is configured but target_min has readonly=false. limit_min_expr is only valid for PLC-driven readonly limits.  
- Path: `$.modules.<module>.x-plc.target.limit_min_expr`  

#### Case — limit_max_expr configured for non-readonly target_max
- Severity: ERROR  
- Condition: target_max has readonly=false but x-plc.target.limit_max_expr is configured  
- Message: x-plc.target.limit_max_expr is configured but target_max has readonly=false. limit_max_expr is only valid for PLC-driven readonly limits.  
- Path: `$.modules.<module>.x-plc.target.limit_max_expr`  

#### Case — limit_min_expr configured for non-readonly target_limits
- Severity: ERROR  
- Condition: target_limits has readonly=false but x-plc.target.limit_min_expr is configured  
- Message: x-plc.target.limit_min_expr is configured but target_limits has readonly=false. limit_min_expr is only valid for PLC-driven readonly limits.  
- Path: `$.modules.<module>.x-plc.target.limit_min_expr`  

#### Case — limit_max_expr configured for non-readonly target_limits
- Severity: ERROR  
- Condition: target_limits has readonly=false but x-plc.target.limit_max_expr is configured  
- Message: x-plc.target.limit_max_expr is configured but target_limits has readonly=false. limit_max_expr is only valid for PLC-driven readonly limits.  
- Path: `$.modules.<module>.x-plc.target.limit_max_expr`  

---

### R-PLC-030 — x-plc.value mapping must be coherent with value type

#### Case — enum value with read_expr
- Severity: ERROR  
- Condition: SECoP value type is enum but x-plc.value.read_expr is defined  
- Message: SECoP value is enum, so read_expr must not be defined  
- Path: `$.modules.<module>.x-plc.value.read_expr`  

#### Case — numeric/string value with enum_tag
- Severity: ERROR  
- Condition: SECoP value type is numeric or string but x-plc.value.enum_tag is defined  
- Message: SECoP value is numeric or string, so enum_tag must not be defined  
- Path: `$.modules.<module>.x-plc.value.enum_tag`  

---

### R-PLC-031 — x-plc.value mapping should be configured

#### Case — enum_tag missing for enum value
- Severity: WARNING  
- Condition: SECoP value type is enum and x-plc.value.enum_tag is not configured  
- Message: The field x-plc.value.enum_tag is not configured  
- Path: `$.modules.<module>.x-plc.value.enum_tag`  

#### Case — read_expr missing for numeric/string value
- Severity: WARNING  
- Condition: SECoP value type is numeric or string and x-plc.value.read_expr is not configured  
- Message: The field x-plc.value.read_expr is not configured  
- Path: `$.modules.<module>.x-plc.value.read_expr`  

---

### R-PLC-032 — x-plc.target mapping must be coherent with target type

#### Case — enum target with write_stmt
- Severity: ERROR  
- Condition: SECoP target type is enum but x-plc.target.write_stmt is defined  
- Message: SECoP target is enum, so write_stmt must not be defined  
- Path: `$.modules.<module>.x-plc.target.write_stmt`  

#### Case — numeric/string target with enum_tag
- Severity: ERROR  
- Condition: SECoP target type is numeric or string but x-plc.target.enum_tag is defined  
- Message: SECoP target is numeric or string, so enum_tag must not be defined  
- Path: `$.modules.<module>.x-plc.target.enum_tag`  

---

### R-PLC-033 — x-plc.target mapping should be configured

#### Case — enum_tag missing for enum target
- Severity: WARNING  
- Condition: SECoP target type is enum and x-plc.target.enum_tag is not configured  
- Message: The field x-plc.target.enum_tag is not configured  
- Path: `$.modules.<module>.x-plc.target.enum_tag`  

#### Case — write_stmt missing for numeric/string target
- Severity: WARNING  
- Condition: SECoP target type is numeric or string and x-plc.target.write_stmt is not configured  
- Message: The field x-plc.target.write_stmt is not configured  
- Path: `$.modules.<module>.x-plc.target.write_stmt`  

---

### R-PLC-034 — Out-of-range configuration

#### Case — used on non-numeric
- Severity: ERROR  
- Condition: outofrange_min or outofrange_max is configured for a non-numeric value type  
- Message: outofrange_min/outofrange_max are only allowed for numeric SECoP value types ('double' or 'int')  
- Path: `$.modules.<module>.x-plc.value`  

#### Case — only one bound defined
- Severity: ERROR  
- Condition: only one of outofrange_min or outofrange_max is defined  
- Message: The out-of-range feature requires both outofrange_min and outofrange_max to be set  
- Path: `$.modules.<module>.x-plc.value`  

---

### R-PLC-035 — enum_tag_is_bool requires enum members 0 and 1

#### Case — enum member value other than 0 or 1
- Severity: ERROR  
- Condition: x-plc.value.enum_tag_is_bool or x-plc.target.enum_tag_is_bool is TRUE and the enum has members with values other than 0 and 1  
- Message: enum_tag_is_bool is TRUE, so the enum members must only use the values 0 and 1. Invalid members: \<list\>  
- Path: `$.modules.<module>.x-plc.value.enum_tag_is_bool` or `$.modules.<module>.x-plc.target.enum_tag_is_bool`  

---

### R-PLC-036 — handle_nan only allowed for double values

#### Case — value type is not double
- Severity: ERROR  
- Condition: x-plc.value.handle_nan is TRUE and the SECoP value type is not 'double'  
- Message: x-plc.value.handle_nan is only allowed for SECoP value type 'double'  
- Path: `$.modules.<module>.x-plc.value.handle_nan`  

---

### R-PLC-040 — clear_errors command statement

#### Case — cmd_stmt missing or empty
- Severity: WARNING  
- Condition: module defines clear_errors but x-plc.clear_errors.cmd_stmt is missing or empty  
- Message: Missing PLC command statement for clear_errors. The generator will clear SECoP ErrorReport only (by default). If you would like the command to perform an extra action, write it in cmd_stmt.  
- Path: `$.modules.<module>.x-plc.clear_errors` or `$.modules.<module>.x-plc.clear_errors.cmd_stmt`  

---

### R-PLC-041 — clear_errors x-plc block only allowed when command exists

#### Case — x-plc.clear_errors without SECoP clear_errors command
- Severity: ERROR  
- Condition: x-plc.clear_errors is present but the module does not define the SECoP command clear_errors  
- Message: x-plc.clear_errors is present but the module does not define the SECoP command 'clear_errors'  
- Path: `$.modules.<module>.x-plc.clear_errors`  

---

### R-PLC-050 — Custom parameter x-plc entries must match existing accessibles

#### Case — parameter not found in accessibles
- Severity: ERROR  
- Condition: x-plc.custom_parameters key does not refer to an existing SECoP accessible  
- Message: x-plc.custom_parameters entry is present but the SECoP accessible does not exist  
- Path: `$.modules.<module>.x-plc.custom_parameters.<name>`  

#### Case — parameter name does not start with '_'
- Severity: ERROR  
- Condition: x-plc.custom_parameters key does not start with '_'  
- Message: Only customised SECoP parameters (names starting with '_') may appear under x-plc.custom_parameters  
- Path: `$.modules.<module>.x-plc.custom_parameters.<name>`  

#### Case — entry refers to a command
- Severity: ERROR  
- Condition: x-plc.custom_parameters key refers to a command accessible  
- Message: Entry is a customised command, not a customised parameter, so it must not appear under x-plc.custom_parameters  
- Path: `$.modules.<module>.x-plc.custom_parameters.<name>`  

---

### R-PLC-051 — Custom parameter mapping must be coherent with type

#### Case — enum parameter with read_expr
- Severity: ERROR  
- Condition: custom parameter type is enum but read_expr is defined  
- Message: enum parameters must not define read_expr  
- Path: `$.modules.<module>.x-plc.custom_parameters.<name>.read_expr`  

#### Case — numeric/string parameter with enum_tag
- Severity: ERROR  
- Condition: custom parameter type is numeric or string but enum_tag is defined  
- Message: SECoP type is numeric or string, so enum_tag must not be defined  
- Path: `$.modules.<module>.x-plc.custom_parameters.<name>.enum_tag`  

---

### R-PLC-052 — Custom parameter mapping should be configured

#### Case — enum_tag missing for enum parameter
- Severity: WARNING  
- Condition: custom parameter type is enum and enum_tag is not configured  
- Message: x-plc.custom_parameters.\<name\>.enum_tag is not configured  
- Path: `$.modules.<module>.x-plc.custom_parameters.<name>.enum_tag`  

#### Case — read_expr missing for numeric/string parameter
- Severity: WARNING  
- Condition: custom parameter type is numeric or string and read_expr is not configured  
- Message: x-plc.custom_parameters.\<name\>.read_expr is not configured  
- Path: `$.modules.<module>.x-plc.custom_parameters.<name>.read_expr`  

---

### R-PLC-053 — Custom parameter enum_tag_is_bool requires enum members 0 and 1

#### Case — enum member value other than 0 or 1
- Severity: ERROR  
- Condition: x-plc.custom_parameters.\<name\>.enum_tag_is_bool is TRUE and the enum has members with values other than 0 and 1  
- Message: enum_tag_is_bool is TRUE, so the enum members must only use the values 0 and 1. Invalid members: \<list\>  
- Path: `$.modules.<module>.x-plc.custom_parameters.<name>.enum_tag_is_bool`  

---

### R-PLC-060 — exclude_condition must not be empty

#### Case — exclude_condition present but empty
- Severity: WARNING  
- Condition: x-plc.exclude_condition is present but empty (when absent, the module is always included and no finding is produced)  
- Message: The field x-plc.exclude_condition is present but empty  
- Path: `$.modules.<module>.x-plc.exclude_condition`