# Name: Interface for Network OPS (INF4NET)

## Description

As network operations evolve toward AI-driven, agent-assisted workflows, controllers and
AI agents need to directly understand and invoke the capabilities of multi-vendor network
elements. Existing southbound interfaces (NETCONF/YANG, gNMI, SNMP, vendor CLIs) offer
little self-description and no agent-oriented discovery. The Model Context Protocol (MCP)
and Agent-to-Agent (A2A) protocols provide minimal frameworks for discovery, invocation,
and agent collaboration, but network operations additionally require capability
negotiation, metadata, operations semantics, and accurate translation of operator intent
into machine-executable operations.

The role of this effort is to facilitate such interoperability, so that capabilities of
multi-vendor network elements can be discovered and invoked consistently by controllers
and AI agents. The effort will work on defining the following building blocks: capability
negotiation (discovery, version awareness); a Schema for tool/resource metadata and a
uniform YANG/CLI mapping; a Profile adding network operations semantics (authorization,
notifications, transactions); an Intent-to-Machine-Language Template that translates
operator intent into unambiguous machine language and operations; and deployment modes
covering legacy devices through a proxy gateway. All work builds on the MCP/A2A protocols.

Providing a standard and interoperable southbound interface is essential to absorbing
device heterogeneity and enabling end-to-end automated operations across vendors. This
BoF seeks to build consensus around establishing a working group to define an MCP/A2A-based
southbound interface, Schema, Profile, Intent-to-Machine-Language Template, and deployment
modes for network element management.

## Required Details

- Status: WG forming
- Responsible AD: TBD (proposed: OPS area)
- BOF proponents:
    - Xiaoqiu Zhang <zhangxiaoqiu@chinamobile.com> (China Mobile)
    - Fei Zhao <yiming.zf@alibaba-inc.com> (Alibaba)
    - Guanming Zeng <zengguanming@huawei.com> (Huawei)
    - Shengnan Yue <yueshengnan@chinamobile.com> (China Mobile)
    - Jinjie Yan <yan.jinjie@zte.com.cn> (ZTE Corporation)
    - Feng Yang <yangfeng@chinamobile.com> (China Mobile)
    - Changwang Lin <linchangwang.04414@h3c.com> (New H3C Technologies Co., Ltd.)
    - Jiangtao Li <lijt@unitechs.com> (China Unitechs)
- Number of people expected to attend: 80
- Length of session (1 or usually 2 hours): 2 hours
- Conflicts (whole Areas and/or WGs)
    - Chair Conflicts: TBD
    - Technology Overlap: OPSAWG, NMOP, NETCONF, NETMOD
    - Key Participant Conflict: TBD (proponents also participate in AINETOPS, OPSAWG, NMOP, ICON)

## Information for IAB/IESG

To allow evaluation of your proposal, please include the following items:

- Any protocols or practices that already exist in this space:
    - Southbound management of network elements (mature and standardized: NETCONF/RESTCONF/YANG
      and NACM, see RFC 6241, RFC 8341, etc.; gNMI, SNMP, telemetry)
    - Model Context Protocol (MCP) and Agent-to-Agent (A2A), providing
      tool/resource/notification/authorization and agent collaboration abstractions,
      governed in a vendor-neutral manner by the Agentic AI Foundation / Linux Foundation
        - https://modelcontextprotocol.io/
- Which (if any) modifications to existing protocols or practices are required:
    - This effort does not modify the MCP/A2A specifications themselves; network-side
      capability negotiation, Schema, and Profile are defined on top of existing MCP/A2A
      primitives (tools, resources, notifications, authorization, agent capabilities)
    - Network operations semantics (transaction rollback, network-aware notifications) are
      defined within the Profile using combinations and constraints of existing MCP/A2A primitives
    - Intent-to-machine-language translation is addressed through the
      Intent-to-Machine-Language Template and semantic anchoring (e.g., YANG) rather
      than a new protocol or language
- Which (if any) entirely new protocols or practices are required:
    - This effort does not require an entirely new protocol; only where the gap analysis
      demonstrates that existing MCP/A2A primitives are insufficient would a limited set of
      incremental proposals be brought upstream to the Agentic AI Foundation
- Open source projects (if any) implementing this work:
    - MCP gateway/proxy prototypes have been implemented and verified on Huawei and New H3C
      devices; no special hardware requirements, existing devices can be enabled by software
      upgrade
- Co-ordination with Open source work:
    - The MCP and A2A specifications are governed by the Agentic AI Foundation / Linux
      Foundation; this effort maintains information exchange and coordination with that
      organization

## Agenda

Draft agenda:

1. Administrivia and purpose of the BoF (Chairs and ADs) [5 : 5/120]
2. Scene-setting, problem statement, and gap analysis (TBD) [15 : 20/120]
    - Show the fragmented southbound interface landscape and the pain of multi-vendor,
      cross-domain diagnosis
    - Show why controllers and AI agents need tool discovery, self-description, and
      interactive operation
3. Operator use cases and requirements (Xiaoqiu Zhang) [15 : 35/120]
    - Cross-domain multi-vendor troubleshooting: TWAMP, in-situ flow measurement
    - Bulk changes with rollback
4. Solution requirements: capability negotiation, Schema, Profile, intent mapping, and
   deployment modes (TBD) [20 : 55/120]
    - Explain solution-independent requirements for an MCP/A2A-based southbound interface
    - Explain how operator intent is accurately translated into machine-executable
      operations, and the role of the Intent-to-Machine-Language Template
5. Draft charter (TBD) [15 : 70/120]
6. Open discussion (All) [45 : 115/120]
    - Some big topics for discussion
    - The usual BoF questions
7. Wrap-up / Next steps (Chairs and ADs) [5 : 120/120]

## Links to the mailing list, draft charter if any (for WG-forming BoF), relevant Internet-Drafts, etc.

- Mailing List: AINETOPS (https://mailarchive.ietf.org/arch/browse/ainetops/); related discussion may take place on the AINETOPS list first
- Draft charter: TBD (see the INF4NET Working Group Charter draft)
- Relevant Internet-Drafts
    - Problem Statement
        - "MCP for AIOps: Problem Statement and Gap Analysis" <https://datatracker.ietf.org/doc/draft-zhang-opsawg-mcp-aiops-gap/>
    - Use Cases and Requirements
        - "MCP for AIOps: Use Cases and Requirements" <https://datatracker.ietf.org/doc/draft-yue-opsawg-mcp-aiops-usecases-requirements/>
    - Architectures and Approaches
        - "MCP/A2A for AIOps: Applicability of A2A to the Network Management" <https://datatracker.ietf.org/doc/draft-yang-nmrg-a2a-nm/>
        - "MCP for AIOps: Applicability of MCP for the Network Management" <https://datatracker.ietf.org/doc/draft-yang-nmrg-mcp-nm/>
        - "A2A for AIOps: Applicability for Controller-Device Agent Collaboration" <https://datatracker.ietf.org/doc/draft-yan-opsawg-a2a-aiops-controller-device/>
    - Measurement and Troubleshooting
        - "MCP for AIOPS: MCP-based Network Measurement Framework" <https://datatracker.ietf.org/doc/draft-yyz-rtgwg-mcp-network-measurement/>
        - "MCP for AIOPS: Using MCP for Intent-Based Network Troubleshooting Automation" <https://datatracker.ietf.org/doc/draft-yyz-rtgwg-mcp-troubleshooting/>
    - Related Work
        - MCP and A2A specifications and their governing organization <https://modelcontextprotocol.io/>
