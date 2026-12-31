# INF4NET (Interface for Network OPS) Working Group Charter

**Status**: WG forming (BoF phase)
**Area**: OPS (proposed)
**Responsible AD**: TBD
**Chairs/Proponents**: China Mobile and co-proponents (TBC)
**Version**: v0.6 (draft for submission)

---

As network operations evolve toward AI-driven, agent-assisted workflows, controllers and
AI agents need to directly understand and invoke the capabilities of multi-vendor network
elements. Existing southbound interfaces (NETCONF/YANG, gNMI, SNMP, vendor CLIs) offer
little self-description and no agent-oriented discovery. The Model Context Protocol (MCP)
and Agent-to-Agent (A2A) protocols provide minimal frameworks for discovery, invocation,
and agent collaboration, but network operations additionally require capability
negotiation, metadata, operations semantics, the ability to accurately translate operator
intent into machine-executable operations, and automated, interoperable discovery and
management mechanisms that also accommodate legacy devices.

## 1. Goals

To define a standardized southbound management interface and negotiation mechanism that
wraps existing capabilities (CLI, YANG/NETCONF, etc.) as MCP/A2A tools and resources, and
to accurately translate operator intent into machine-executable language and operations,
so that controllers and AI agents can directly drive network elements in a standardized,
negotiable way, enabling end-to-end automated network operations.

## 2. Scope of Work

1. **Requirements, use cases, and gap analysis**: identify the use cases and requirements
   for controllers and AI agents driving southbound interfaces, and analyze the gaps of
   current MCP/A2A applications in intelligent network operations.
2. **Capability negotiation**: specify how device management capabilities are exposed as
   MCP/A2A tools, resources, and agent capabilities, including capability discovery and
   version awareness.
3. **Schema**: specify MCP/A2A tool/resource metadata and agent capability metadata,
   semantic anchoring, and a unified YANG/CLI to MCP mapping.
4. **Unified southbound MCP/A2A Profile**: adapt MCP/A2A to network operations mechanisms,
   including authorization management, notification model, transactions and rollback, and
   network-aware notifications.
5. **Deployment modes**: define MCP/A2A server deployment modes for legacy devices that
   cannot be upgraded to MCP/A2A, and for devices with native MCP/A2A capability.
6. **Intent-to-machine-language translation**: translate operator intent into
   unambiguous machine language and operations.

## 3. Relationship to Existing IETF Mechanisms

The working group will reuse existing IETF mechanisms: existing southbound capabilities
(NETCONF/YANG, gNMI, CLI, etc.) serve as the objects wrapped as MCP/A2A tools, resources,
and agent capabilities, and existing authentication and authorization mechanisms (e.g.,
NACM, OAuth) are reused for capability access control.

## 4. Out of Scope

The working group will **not**:

- Modify, fork, or replace the MCP/A2A specifications themselves;
- Define new transport protocols or session mechanisms;
- Standardize AI agent behavior, reasoning, planning, or learning capabilities;
- Redefine capabilities already covered by existing southbound protocols such as
  NETCONF/YANG (these are reused as wrapped objects, not redefined);
- Work on specific issues within the MCP/A2A specifications themselves.

## 5. Deliverables

### Standards Track

- **MCP/A2A Southbound Management Profile** (Standards Track): define network operations
  semantics and the MCP/A2A wrapping of existing southbound capabilities, including
  authorization management, notification model, transactions and rollback,
  network-aware notifications, and the negotiation mechanism for capability discovery
  and version awareness.
- **MCP/A2A Tool/Resource Metadata Schema** (Standards Track): specify MCP/A2A
  tool/resource metadata, agent capability metadata, semantic anchoring, and a unified
  YANG/CLI to MCP mapping.

### Informational

- **Requirements, Use Cases, and Gap Analysis** (Informational): identify use cases and
  requirements for controllers and AI agents driving southbound interfaces, and the gaps
  of current MCP/A2A applications in intelligent network operations.
- **Intent-to-Machine-Language Template** (Informational): a structured template
  and guidance that translates operator intent into unambiguous, machine-executable
  language and operations.
- **Deployment Modes** (Informational): define MCP/A2A server deployment modes and proxy
  gateway solutions for coexistence of legacy devices and MCP/A2A-capable devices.
