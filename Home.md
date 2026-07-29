# `trovis-modbus` Python library

<br/>

<img width="100%" alt="SAMSON TROVIS controllers" src="images/cover_pic.png" />

<br/>`trovis-modbus` is a transport-agnostic Python library for reading from and writing to SAMSON TROVIS 557x (and compatible OEM variants) heating and district heating controllers over Modbus.

The library was developed primarily as the backend for the corresponding Home Assistant integration [`trovis-modbus-hass`](https://github.com/Tom-Bom-badil/trovis-modbus-hass). As it is independent of Home Assistant, however, it can also be used by other Python applications and (home) automation platforms.

`trovis-modbus` does not create or manage the Modbus transport itself. Instead, the calling application provides a `modbus_connection.ModbusUnit`, which the library uses to communicate with the controller.

Based on the detected controller model, the selected hydraulic system, the configured sensor and input assignments, the enabled functions, and the controller parameters, the library determines which registers and coils are valid for the actual installation. It then exposes these data points, together with their metadata and read/write capabilities, to the calling application.

## Project scope

The project as a whole (library + HA integration) provides a practical control and monitoring model for the essential TROVIS functions.

It is intended for automatic device discovery, operational monitoring, and occasional fine adjustment of already commissioned heating systems.

It does not attempt to reproduce every controller menu, parameter level, special function, register or coil (there are thousands of them). It is also not meant as initial commissioning tool for a new heating system; use the stand-alone SAMSON TrovisView Windows application instead (you can download it for free from the SAMSON Web page).

## Documentation map

| Page | Contents |
| --- | --- |
| [Architecture and scope](Architecture-and-Scope) | Responsibilities, transport separation, package structure, and source hierarchy |
| [Controller profiles and hydronic model](Controller-Profiles-and-Hydronic-Model) | Supported models, probing, system code numbers, Rk roles, subsystems, and sensor variants |
| [Datapoints, reading, and writing](Datapoints-Reading-and-Writing) | Catalog metadata, grouped polling, invalid values, write access, operating modes, date/time values, and derived values |
| [Usage and examples](Usage-and-Examples) | Installation, connection examples, probing, reading, writing, diagnostics, and the command-line query tool |
| [Development and contributions](Development-and-Contributions) | Local setup, tests, branch structure, contribution workflow, CI, and releases |
| [Current limits and planned work](Current-Limits-and-Planned-Work) | Deliberately deferred topics and ownership boundaries |

## Where to start

- Application developers should begin with [Usage and examples](Usage-and-Examples).
- Contributors should read [Architecture and scope](Architecture-and-Scope) and
  [Development and contributions](Development-and-Contributions).
- Integrations that create entities or user interfaces should also read
  [Datapoints, reading, and writing](Datapoints-Reading-and-Writing), especially
  the metadata and write-safety sections.

## Documentation policy

The README remains intentionally short and release-independent. Detailed or changeable information belongs in this wiki, while release-specific changes belong in the GitHub release notes.
