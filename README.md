# PLC and HMI connectors for Claude desktop

Connectors that let Claude read, audit and program PLC and HMI projects: one **Program** and one **HMI** connector per brand.
Each connector is a single `.mcpb` file: download it, double-click it, and Claude desktop adds it as an extension.
No Python and no build step.

**Download page:** https://YOUR-USERNAME.github.io/plc-claude-connectors/
**All files:** see [Releases](../../releases) or the [`connectors`](connectors) folder.

## Connectors

| Brand | Program | HMI |
|---|---|---|
| Siemens | **TIA Portal – Program** (`Siemens-TIA-Program-0.4.0.mcpb`) | **WinCC HMI** (`Siemens-WinCC-HMI-0.4.0.mcpb`) |
| Mitsubishi | **GX Works + PLC** (`Mitsubishi-Program-0.2.0.mcpb`) | **GOT / GT Designer3** (`Mitsubishi-GOT-HMI-0.2.0.mcpb`) |
| Rockwell | **Studio 5000 L5X** (`Rockwell-Program-0.2.0.mcpb`) | **FactoryTalk View** (`Rockwell-FactoryTalk-HMI-0.2.0.mcpb`) |
| Other | **Modbus TCP** (`Modbus-TCP-0.1.0.mcpb`) | **Weintek EasyBuilder Pro** (`Weintek-EasyBuilder-HMI-0.2.0.mcpb`) |

### What they do
- **Siemens TIA Portal – Program:** reads blocks (SCL/XML), tags, UDTs and DBs, and compiles. It audits the program with rules and a score, and finds where each tag is used and written. It also explains why an output is off, and shows the hardware, network and I/O map. It writes SCL or XML blocks and PLC tags, with an XML backup first.
- **Siemens WinCC HMI:** builds an HMI in one step from PLC data blocks: tags, an overview screen and alarms. It also adds alarm screens and navigation buttons, and audits HMI tags against the PLC. Works with Unified and Comfort/Advanced panels.
- **Mitsubishi Program:** audits and traces GX Works2/3 program exports. It reads and writes PLC devices live over SLMP (FX5U, iQ-F, iQ-R, Q, L).
- **Rockwell Program:** audits and traces L5X exports: tags, ladder rungs, ST, AOIs, UDTs and modules. It writes new L5X files for you to import.
- **HMI file connectors (GOT, FactoryTalk View, Weintek):** audit the exported tag and alarm lists, and build new import files in exactly the same format.
- **Modbus TCP:** reads and writes coils and registers on any Modbus TCP device.

## Install
1. Install **Claude desktop**.
2. Download a `.mcpb` file and double-click it, or go to Claude desktop → Settings → Extensions → Advanced → Install extension.
3. Fill in the connector's settings (IP address, folder or TIA options).
4. Siemens connectors also need TIA Portal V17–V21 with **TIA Openness** installed, and your Windows user must be in the group **Siemens TIA Openness**.

## Safety
- Every write is shown first as a proposal, and runs only after you approve it.
- Writes are **off** until you switch on *Allow writes* in the connector's settings.
- No connector downloads a program to a PLC or HMI. You do that in the engineering software.
- Writing to a live PLC can move a machine. Try the connectors on a copy of the project, or on a PLC that is not running a machine.

## Status
Version 0.x. The connectors were tested against simulators and sample files: a model of Siemens Openness, an SLMP server, a Modbus server, L5X files and HMI export files. They have not yet been tested on real TIA Portal, GX Works, Studio 5000 or HMI software. Audit findings can include false alarms, so check each one before acting on it.

These connectors are independent. They are not made, approved or supported by Siemens, Mitsubishi Electric, Rockwell Automation, Weintek or Anthropic. Product names belong to their owners.
