# Code Generator — User Guide

This page gives a simple practical overview of the SECoP PLC code generator: what it contains, what it does, and how to use it to create your own PLC SEC Node.

---

## 1. Code generator structure

The code generator lives under the `code-generator/` directory of the repository.

Its internal structure is intentionally split into a few simple layers:

- `main.py`  
  Entry point of the application. It runs the full pipeline from input configuration file to generated outputs.

- `model/`  
  Pydantic models used to validate and normalise the JSON configuration file.

- `validators/`  
  Validation orchestration.

- `rules/`  
  Business rules applied after Pydantic validation. These rules generate the validation report.

- `resolve/`  
  Intermediate resolved models used by the generators.  
  The generator currently uses two resolved views:
  - one focused on **module classes**
  - one focused on **real modules / SEC Node instance data**

- `generators/`  
  Code generation layer. It generates:
  - PLC Structured Text files
  - a single PLCopenXML importable file containing all the required PLC code

- `utils/`  
  Naming helpers, constants and other shared utilities.

- `inputs/`  
  Example input configuration files.

- `outputs/`  
  Generated outputs such as reports, resolved models, Structured Text, PLCopenXML files and task lists.  
  Intermediate files (raw, normalised and resolved models) are written to the `internal/` sub-folder.

You do not need to modify the internal source tree in order to use the tool.  
For normal use, the important parts are:

- the input configuration file
- the command line used to run the tool
- the generated outputs

---

## 2. What the application does

Current pipeline:

### 0) Parse CLI arguments

The application is executed from the command line, from the `src` folder (or with Docker, see [Code Generator ‐ Docker](https://github.com/SampleEnvironment/SECoP-PLC/wiki/Code-Generator-%E2%80%90-Docker)).

Example:

```bash
python -m codegen.main --config ../inputs/examples/secnodeplc_demo_config.json --out ../outputs
```

Main arguments:

- `--config`  
  Path to the input configuration file

- `--out`  
  Output directory where generated files will be written

The input configuration file is a JSON file containing:

- the SEC Node structure
- the required `x-plc` tooling data

For details, refer to:

- [Code Generator ‐ Configuration File Guide](https://github.com/SampleEnvironment/SECoP-PLC/wiki/Code-Generator-%E2%80%90-Configuration-File-Guide)
- [Code Generator ‐ SEC Node PLC Demo ‐ Configuration File](https://github.com/SampleEnvironment/SECoP-PLC/wiki/Code-Generator-%E2%80%90-SEC-Node-PLC-Demo-%E2%80%90-Configuration-File)

### 1) Load the input JSON file into a raw Python dict

The input configuration file is loaded exactly as written by the user.

Generated output:

- `internal/raw_config.json`  
  Copy of the raw input configuration used for traceability and debugging.

### 2) Validate and normalise it with Pydantic

The JSON file is validated against the configuration model and normalised into a consistent internal representation.

Generated output:

- `internal/normalized_config.json`  
  Normalised configuration after applying the Pydantic model.

### 3) Run business-rule validation and write a validation report

After structural validation, the business rules are applied.

Generated output:

- `validation_report.json`  
  Report containing warnings and errors found in the configuration.

If at least one validation error is found, PLC code generation stops at this stage.

For details, refer to:

- [Code Generator ‐ Business Rules](https://github.com/SampleEnvironment/SECoP-PLC/wiki/Code-Generator-%E2%80%90-Business-Rules)
- [Code Generator ‐ Validation report example](https://github.com/SampleEnvironment/SECoP-PLC/wiki/Code-Generator-%E2%80%90-Validation-report-example)

### 4) Resolve module-class data

The application builds a resolved model focused on module classes. Similar modules are grouped into one module class.

This resolved view is used for artefacts that are generated once per class of module, such as:

- DUTs / TYPEs
- module class function blocks

Generated output:

- `internal/resolved_module_classes.json`  
  Resolved model containing the information required at module-class level.

### 5) Resolve real-module / SEC-Node data

The application builds a second resolved model focused on:

- the real SEC Node
- real module instances
- PLC mapping information used by PRGs

Generated output:

- `internal/resolved_real_modules.json`  
  Resolved model containing the information required at real-module and SEC Node level.

### 6) Generate PLC Structured Text files from resolve models

The Structured Text generation stage creates the PLC code in `.st` format.

Generated output:

- `st/` directory  
  Contains all generated Structured Text files:
  - ``GVL_SecNode`` global variable list
  - ``SecopInit``, ``SecopMapFromPlc``, ``SecopMapToPlc`` PRGs
  - ``FB_SecopProcessModules``
  - one `FB_Module_<class>` per module class
  - one `ST_Module_<class>` / `ET_Module_<class>_...` per required DUT
  - `modules/` subdirectory containing module-class DUTs and FBs

This Structured Text output is useful both for inspection and as the source used for PLCopenXML conversion.

### 7) Generate a task list for manual PLC integration work

If some parts of the PLC integration cannot be generated automatically, the application generates a task list.

Generated output:

- `tasklist.json`  
  List of manual tasks that still need to be completed by the PLC developer / integrator.

The generated Structured Text and PLCopenXML file also contain task markers such as `TASK-001`, `TASK-002`, etc., linked to this task list.

For an example, refer to:

- [Code Generator ‐ Task list example](https://github.com/SampleEnvironment/SECoP-PLC/wiki/Code-Generator-%E2%80%90-Task-list-example)

### 8) Convert the Structured Text files to a PLC IDE importable XML file

After the Structured Text files are generated, they are packaged into a single PLCOpenXML file
importable from the PLC IDE.

The conversion is performed from the already generated contents of the `st/` directory.

Generated output:

- `plcopenxml/SecNode.xml`  
  A single PLCOpenXML file containing all generated artefacts:
  - enum types (`ET_Module_*`)
  - struct types (`ST_Module_*`)
  - function blocks (`FB_Module_*`, `FB_SecopProcessModules`)
  - programs (`SecopInit`, `SecopMapFromPlc`, `SecopMapToPlc`)
  - global variable list (`GVL_SecNode`)

The file is compliant with the PLCOpen XML TC6 format (`xmlns="http://www.plcopen.org/xml/tc6_0200"`)
and can be imported directly into Codesys-based IDEs such as Schneider Electric Machine Expert.

On import, all artefacts appear grouped inside a folder named **SecNode** in the IDE project tree,
making it easy to identify the generated code.


---

## 3. How to use it to generate your own PLC SEC Node

### 1) Prepare the application project on PLC IDE. Adjust library parameters

From the PLC IDE, install and add the required libraries:

1. **SECoP**  
   https://github.com/SampleEnvironment/SECoP-PLC/tree/master/releases/codesys-library

2. **StringUtils**  
   Codesys library for string handling

2. **Any extra vendor-specific library if required**  
   for example, a library to handle the SEC Node TCP server

The PLC SEC Node has been tested on Schneider Electric M251 and M262 PLCs.  
Therefore, a function block `FB_ASCIIoverTCPserver` exists in the SECoP CODESYS library, under:

- `Vendor-specific/Schneider Electric/Tcp server`

If you use a different platform and make it work, please follow the CODESYS library update instructions in the repository README and add your platform-specific code to the Vendor-specific folder once it has been tested on real equipment.

Also configure the required project defines in the compile options.

The PRG `Server` of the CODESYS library uses statements such as:

```text
{IF project_defined(SCHNEIDER_ELECTRIC)}
```

to determine, at compile time, which vendor-specific pieces of code will be used.

At the moment, the only platform integrated is:

- `SCHNEIDER_ELECTRIC`

It is also recommended to adjust some library GPL parameters.

`SECoP.GPL.Gc_uiMaxSizeMessage` must be greater than the length of the SEC Node [structure report](https://sampleenvironment.github.io/secop-site/specification/descriptive.html#properties-and-descriptive-data) in JSON (e.g. 100 characters more, to leave room for the rest of the `describing` message) and less than or equal to 32767.  

`SECoP.GPL.Gc_uiMaxNoOfClients` depends on the controller capabilities.  
A high number of simultaneous clients increases PLC CPU cycle time, especially on platforms where process logic and communications do not run on separate cores.

For example:

- on an **M251**, a maximum of about **3 clients** may be appropriate
- on an **M262**, **10 or more clients** may be possible

If you are using the Schneider Electric platform, configure `GPL_TcpServer_SE` as follows:

| Parameter | Recommended value | Notes |
|---|---:|---|
| `Gc_uiDataTransferChunkSize` | `Tcp Buffer Size` | Maximum buffer size for send/receive in one function call. Example values: M251 = 2048, M262 = 20000 |
| `Gc_uiSendingMessageMaxSize` | Same value as `SECoP.GPL.Gc_uiMaxSizeMessage` | Maximum size of a message to be sent. Example value: 20000. If greater than Gc_uiDataTransferChunkSize above, message is split into several chunks that will be sent in consecutive function calls. For M262, it is recommended to set it equal to Gc_uiDataTransferChunkSize to avoid message splitting |

`GPL.Gc_uiTCPServerMaxConnections` in the `TcpUdpCommunication` library needs to be set to the same value as `SECoP.GPL.Gc_uiMaxNoOfClients`

---

### 2) Design the SEC Node structure

Define the SEC Node structure according to the SECoP protocol specification.

When choosing the data types for the module parameters, note that in the PLC the best available resolution will be used.

If a SECoP type is configured as `int`, the PLC type will be `DINT`.

If a SECoP type is configured as `double`, the PLC type will be `LREAL`

If a module is conceptually boolean, use an **ENUM** type instead of `bool`, and configure members `0` and `1` with the required key descriptions.
This avoids ambiguity when interpreting messages containing:

- `TRUE` / `FALSE`
- `0` / `1`

It also provides additional advantages, such as:

- explicit descriptions for each state (`On` / `Off`, `Running` / `Stopped`, etc.)
- possibility of adding extra states if needed (`Uninstalled`, `Disabled`, etc.)

If am module type is set to `string`, the protocol property `maxchars` becomes mandatory so that the PLC can dimension the string. And the same applies to `maxlen` when using arrays.

The initial `pollinterval` value is set to 5 s. If 5 s is outside the configured range, the `max` value is used (or the `min` value if there is no `max`).

---

### 3) Prepare the configuration file

Create the configuration file containing:

- the SEC Node structure
- the required PLC tooling information

Refer to:

- [Code Generator ‐ Configuration File Guide](https://github.com/SampleEnvironment/SECoP-PLC/wiki/Code-Generator-%E2%80%90-Configuration-File-Guide)
- [Code Generator ‐ SEC Node PLC Demo ‐ Configuration File](https://github.com/SampleEnvironment/SECoP-PLC/wiki/Code-Generator-%E2%80%90-SEC-Node-PLC-Demo-%E2%80%90-Configuration-File)

---

### 4) Run the code generator

Execute the code generator, for example:

```bash
python -m codegen.main --config ../inputs/examples/secnodeplc_demo_config.json --out ../outputs
```

Then:

- review the validation report
- fix validation errors
- complete any missing configuration fields

Refer to:

- [Code Generator ‐ Validation report example](https://github.com/SampleEnvironment/SECoP-PLC/wiki/Code-Generator-%E2%80%90-Validation-report-example)
- [Code Generator ‐ Business Rules](https://github.com/SampleEnvironment/SECoP-PLC/wiki/Code-Generator-%E2%80%90-Business-Rules)

---

### 5) Import the generated PLC code

Import the generated PLCopenXML file containing the SEC Node code into the PLC project.

Add Program-POU calls to PLC Task Configuration, in this order: `SecopMapFromPlc`, `SECOP.Server`, `SecopMapToPlc`

Use a cyclic task, preferably separate from the process control tasks and with a lower priority.  
If a watchdog is configured for this task, set it high (e.g. 1 s): cycle time peaks are observed when clients connect to or disconnect from the TCP server.

---

### 6) Complete the remaining PLC implementation using the task list

Use the generated task list to complete the remaining pieces of code.

Refer to:

- [Code Generator ‐ Task list example](https://github.com/SampleEnvironment/SECoP-PLC/wiki/Code-Generator-%E2%80%90-Task-list-example)

You may also refer to the PLC SEC Node demo project as a reference.

---

### 7) Build the project

Recommended sequence:

- Clean all
- Build project
- Check for SECoP library version warnings

---

### 8) Test the SEC Node

- Run a SECoP client
- Connect to the SEC Node
- Exchange SECoP messages
- Verify correct behaviour