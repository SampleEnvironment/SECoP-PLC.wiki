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
- Path: $.modules  

---

## B. Module-level rules

### R-MOD-001 — interface_classes must contain exactly one class

#### Case — interface_classes not a list or wrong size

- Severity: ERROR  
- Condition: interface_classes is not a list or does not contain exactly one element  
- Message: interface_classes must be a list with exactly one element  
- Path: $.modules.<module>.interface_classes  

#### Case — invalid interface class value

- Severity: ERROR  
- Condition: interface_classes contains a value different from Readable, Writable or Drivable  
- Message: Invalid interface class  
- Path: $.modules.<module>.interface_classes  

---

### R-MOD-002 — Unsupported features and offset

#### Case — unsupported feature

- Severity: ERROR  
- Condition: features contains values different from "HasOffset"  
- Message: Unsupported feature(s) found in module.features  
- Path: $.modules.<module>.features  

#### Case — HasOffset used

- Severity: ERROR  
- Condition: features contains "HasOffset"  
- Message: features includes 'HasOffset', but this PLC SEC node does not implement protocol-level offset handling  
- Path: $.modules.<module>.features  

#### Case — offset accessible defined

- Severity: ERROR  
- Condition: accessible "offset" is defined  
- Message: Module defines 'offset', but this PLC SEC node does not implement the offset accessible  
- Path: $.modules.<module>.accessibles.offset  

---

## C. Class-level rules

### R-CLS-001 — Readable modules must define required accessibles

#### Case — missing value/status/pollinterval

- Severity: ERROR  
- Condition: module is Readable and does not define one or more of value, status or pollinterval  
- Message: Readable modules must define value, status and pollinterval  
- Path: $.modules.<module>.accessibles  

---

### R-CLS-002 — Writable modules must define target

#### Case — missing target

- Severity: ERROR  
- Condition: module is Writable and target is not defined  
- Message: Writable modules must define target  
- Path: $.modules.<module>.accessibles.target  

---

### R-CLS-003 — Drivable modules must define stop

#### Case — missing stop

- Severity: ERROR  
- Condition: module is Drivable and stop is not defined  
- Message: Drivable modules must define stop  
- Path: $.modules.<module>.accessibles.stop  

---

### R-CLS-004 — Forbidden accessibles by class

#### Case — accessible not allowed

- Severity: ERROR  
- Condition: accessible is not allowed for the module interface class  
- Message: Accessible not allowed or implemented on current PLC SEC node for interface class  
- Path: $.modules.<module>.accessibles.<acc>  

---

## D. Accessible rules

### R-ACC-002 — Members structure must match type

#### Case — enum with invalid members

- Severity: ERROR  
- Condition: type is enum and members is not a dictionary  
- Message: Invalid members structure for enum  
- Path: $.modules.<module>.accessibles.<acc>.datainfo.members  

#### Case — tuple with invalid members

- Severity: ERROR  
- Condition: type is tuple and members is not a list  
- Message: Invalid members structure for tuple  
- Path: $.modules.<module>.accessibles.<acc>.datainfo.members  

#### Case — array with invalid members

- Severity: ERROR  
- Condition: type is array and members is not correctly defined  
- Message: Invalid members structure for array  
- Path: $.modules.<module>.accessibles.<acc>.datainfo.members  

---

### R-ACC-003 — Numeric range must be valid

#### Case — min greater or equal to max

- Severity: ERROR  
- Condition: min is greater than or equal to max  
- Message: Invalid numeric range: min must be less than max  
- Path: $.modules.<module>.accessibles.<acc>.datainfo  

---

### R-ACC-003B — min and max must be defined together

#### Case — min defined but max missing

- Severity: ERROR  
- Condition: min is defined but max is missing  
- Message: min is configured but max is missing  
- Path: $.modules.<module>.accessibles.<acc>.datainfo  

#### Case — max defined but min missing

- Severity: ERROR  
- Condition: max is defined but min is missing  
- Message: max is configured but min is missing  
- Path: $.modules.<module>.accessibles.<acc>.datainfo  

---

### R-ACC-004 — target_limits must be within target

#### Case — target_limits min below target min

- Severity: ERROR  
- Condition: target_limits.min is below target.min  
- Message: target_limits.min is outside target range  
- Path: $.modules.<module>.accessibles.target_limits  

#### Case — target_limits max above target max

- Severity: ERROR  
- Condition: target_limits.max is above target.max  
- Message: target_limits.max is outside target range  
- Path: $.modules.<module>.accessibles.target_limits  

---

### R-ACC-005 — string requires maxchars

#### Case — missing or invalid maxchars

- Severity: ERROR  
- Condition: type is string and maxchars is missing or not positive  
- Message: On PLC SEC node, maxchars must be defined and greater than zero for string  
- Path: $.modules.<module>.accessibles.<acc>.datainfo.maxchars  

---

### R-ACC-006 — array requires maxlen

#### Case — missing or invalid maxlen

- Severity: ERROR  
- Condition: type is array and maxlen is missing or not positive  
- Message: maxlen must be defined and greater than zero for array  
- Path: $.modules.<module>.accessibles.<acc>.datainfo.maxlen  

---

### R-ACC-007 — Readonly policy

#### Case — command marked readonly

- Severity: ERROR  
- Condition: accessible type is command and readonly is true  
- Message: The 'readonly' property must not be true for command accessibles  
- Path: $.modules.<module>.accessibles.<acc>.readonly  

#### Case — invalid readonly usage

- Severity: ERROR  
- Condition: accessible is not command and readonly=false is used outside target or pollinterval  
- Message: readonly=false is only allowed for target and pollinterval  
- Path: $.modules.<module>.accessibles.<acc>.readonly  

---

### R-ACC-008 — target type must match value

#### Case — mismatch between target and value types

- Severity: ERROR  
- Condition: target type does not match value type  
- Message: target datainfo type must match value type  
- Path: $.modules.<module>.accessibles.target  

---

### R-ACC-009 — bool type forbidden

#### Case — bool used

- Severity: ERROR  
- Condition: datainfo.type is bool  
- Message: Use enum instead of bool with explicit mapping (0/1)  
- Path: $.modules.<module>.accessibles.<acc>.datainfo.type  

---

### R-ACC-010 — command structure invalid

#### Case — invalid command datainfo

- Severity: ERROR  
- Condition: command datainfo is incorrectly defined  
- Message: Invalid command datainfo structure  
- Path: $.modules.<module>.accessibles.<acc>.datainfo  

---

## E. Status rules

### R-STAT-001 — Invalid status structure

#### Case — incorrect tuple structure

- Severity: ERROR  
- Condition: status is not a tuple(enum, string)  
- Message: status must be tuple(enum, string)  
- Path: $.modules.<module>.accessibles.status  

---

### R-STAT-002 — Missing required status codes

#### Case — missing IDLE/WARN/ERROR

- Severity: ERROR  
- Condition: required status codes are missing  
- Message: status enum must contain required SECoP codes  
- Path: $.modules.<module>.accessibles.status  

---

### R-STAT-003 — BUSY misuse

#### Case — BUSY used incorrectly

- Severity: ERROR  
- Condition: BUSY used in non-drivable module  
- Message: BUSY only allowed for drivable modules  
- Path: $.modules.<module>.accessibles.status  

---

### R-STAT-004 — DISABLED misuse

#### Case — invalid DISABLED value

- Severity: ERROR  
- Condition: DISABLED does not have value 0  
- Message: DISABLED must have value 0  
- Path: $.modules.<module>.accessibles.status  

---

### R-STAT-005 — Extra members

#### Case — additional status codes

- Severity: WARNING  
- Condition: additional status codes defined  
- Message: Additional status members detected  
- Path: $.modules.<module>.accessibles.status  

---

## F. DataInfo rules

### R-DI-001 — Unsupported type

#### Case — type not supported

- Severity: ERROR  
- Condition: datainfo.type is not supported  
- Message: Unsupported datainfo type  
- Path: $.modules.<module>.accessibles.<acc>.datainfo.type  

---

### R-DI-002 — Field coherence

#### Case — invalid field usage

- Severity: ERROR  
- Condition: datainfo fields used with incompatible type  
- Message: Invalid datainfo field for given type  
- Path: $.modules.<module>.accessibles.<acc>.datainfo  

---

## G. PLC / x-plc rules

### R-PLC-010 — Node x-plc configuration

#### Case — tcp missing

- Severity: WARNING  
- Condition: tcp configuration missing  
- Message: x-plc.tcp is not configured  
- Path: $.x-plc.tcp  

#### Case — server_ip missing

- Severity: WARNING  
- Condition: server_ip missing  
- Message: x-plc.tcp.server_ip not configured  
- Path: $.x-plc.tcp.server_ip  

#### Case — server_port missing

- Severity: WARNING  
- Condition: server_port missing  
- Message: x-plc.tcp.server_port not configured  
- Path: $.x-plc.tcp.server_port  

#### Case — interface_healthy_tag missing

- Severity: WARNING  
- Condition: interface_healthy_tag missing  
- Message: x-plc.tcp.interface_healthy_tag not configured  
- Path: $.x-plc.tcp.interface_healthy_tag  

#### Case — secop_version missing

- Severity: WARNING  
- Condition: secop_version missing  
- Message: x-plc.secop_version not configured  
- Path: $.x-plc.secop_version  

#### Case — plc_timestamp_tag missing

- Severity: WARNING  
- Condition: plc_timestamp_tag missing  
- Message: x-plc.plc_timestamp_tag not configured  
- Path: $.x-plc.plc_timestamp_tag  

---

### R-PLC-020 — Module timestamp missing

#### Case — timestamp_tag missing

- Severity: WARNING  
- Condition: module timestamp_tag not configured  
- Message: x-plc.timestamp_tag not configured  
- Path: $.modules.<module>.x-plc.timestamp_tag  

---

### R-PLC-034 — Out-of-range configuration

#### Case — used on non-numeric

- Severity: ERROR  
- Condition: outofrange configured for non-numeric value  
- Message: Out-of-range only allowed for numeric types  
- Path: $.modules.<module>.x-plc.value  

#### Case — only one bound defined

- Severity: ERROR  
- Condition: only one of outofrange_min or outofrange_max is defined  
- Message: Both outofrange_min and outofrange_max must be defined  
- Path: $.modules.<module>.x-plc.value  

---

### R-PLC-040 — clear_errors command

#### Case — missing cmd_stmt

- Severity: WARNING  
- Condition: clear_errors defined without cmd_stmt  
- Message: Missing PLC command statement for clear_errors  
- Path: $.modules.<module>.x-plc.clear_errors  

---

### R-PLC-050 — Custom parameter mismatch

#### Case — parameter not defined

- Severity: ERROR  
- Condition: custom parameter not found in accessibles  
- Message: Custom parameter does not exist  
- Path: $.modules.<module>.x-plc.custom_parameters  

---

### R-PLC-051 — Invalid custom mapping

#### Case — enum with read_expr

- Severity: ERROR  
- Condition: enum parameter configured with read_expr  
- Message: enum parameters must use enum_tag  
- Path: $.modules.<module>.x-plc.custom_parameters  

#### Case — numeric/string with enum_tag

- Severity: ERROR  
- Condition: numeric or string parameter uses enum_tag  
- Message: enum_tag not allowed for numeric or string  
- Path: $.modules.<module>.x-plc.custom_parameters  

#### Case — mapping missing

- Severity: WARNING  
- Condition: no mapping defined  
- Message: mapping not configured  
- Path: $.modules.<module>.x-plc.custom_parameters  
