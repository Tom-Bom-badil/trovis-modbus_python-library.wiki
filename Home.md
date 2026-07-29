
<img width="100%" alt="23fe4ace-e96b-462c-ae9d-6f26b49701f3" src="https://github.com/user-attachments/assets/2afe0be0-614a-4dbd-9fdc-4132434ffd36" />


`trovis-modbus` is the controller-specific, backend-neutral Python library for reading and writing SAMSON TROVIS 557x heating and district-heating controllers over Modbus (including compatible OEM models). It was primarily written to cover the needs of a Home Assistant integration (see [`trovis-modbus-hass`](https://github.com/Tom-Bom-badil/trovis-modbus-hass)); however, it can also be used by any other (home) automation systems.

> [!NOTE]
> The library does not create or own a Modbus transport. It receives a `modbus_connection.ModbusUnit` from the calling application.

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
