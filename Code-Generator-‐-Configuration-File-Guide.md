The configuration file is a JSON file containing two types of data:

1. the SEC Node structure (in the same format as the SEC Node would return in reply to a `describe` message)
2. extra PLC information (also referenced throughout the documentation as PLC-tooling data or `x-plc` parameters) required by the code generator to generate PLC code, initialise the SEC Node correctly, and map process data to the SECoP layer correctly in real time

These two types of data live together in the same JSON tree. In other words, under each SECoP object, an extra `x-plc` object may be added to provide the additional PLC information required for that object.

The `x-plc` parameters exist at two levels:

- **SEC Node level**: `(<node>).x-plc`
- **Module level**: `(<module>).x-plc`

This page documents all `x-plc` parameters currently supported by the SECoP PLC code generator.

Each parameter is described using the following fields:

1. **Type** — data type as defined in the configuration model  
2. **When it applies** — conditions under which the parameter is relevant  
3. **Purpose** — what the parameter represents and why it is needed  
4. **Example value** — taken from the demo configuration file when available  
5. **Where it is used and how** — reference to the generated PLC code (PRG / FB) and how the parameter is used  

For concrete examples, refer to the [configuration file of the demo project](https://github.com/SampleEnvironment/SECoP-PLC/wiki/Code-Generator-%E2%80%90-SEC-Node-PLC-Demo-%E2%80%90-Configuration-File)