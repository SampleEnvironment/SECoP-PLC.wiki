The configuration file is a JSON file containing two types of data:

1. the SEC Node structure (in the same format as the SEC Node would return in reply to a `describe` message)
2. extra PLC information (also referenced throughout the documentation as PLC-tooling data or `x-plc` parameters) required by the code generator to generate PLC code, initialise the SEC Node correctly, and map process data to the SECoP layer correctly on real-time.

These two types of data live together in the same JSON tree. In other words, under each SECoP object, an extra `x-plc` object may be added to provide the additional PLC information required for that object.

The `x-plc` parameters exist at two levels:

- **SEC Node level**: `(<node>).x-plc`
- **Module level**: `(<module>).x-plc`

This page documents all `x-plc` parameters currently supported by the SECoP PLC code generator.

For concrete examples, refer to the demo project configuration file: `secnodeplc_demo_config.json`.

---

## 1. SEC Node-level `x-plc` parameters

### `(<node>).x-plc.tcp.server_ip`

1. **Type**  
   `string`

2. **When it applies**  
   Always

3. **Purpose**  
   IP address of the SEC Node TCP server.

4. **Example value**  
   `"192.168.1.10"`

5. **Where it is used and how**  
   Used in **PRG `SecopInit`** to initialise the SEC Node TCP server IP:
   ```st
   SECOP.GVL.G_st_SecNode.sTcpServerIp := '192.168.1.10';   