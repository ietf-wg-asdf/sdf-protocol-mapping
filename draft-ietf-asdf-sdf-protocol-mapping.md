---
title: "SDF Protocol Mapping"
abbrev: "sdf-protocol-mapping"
category: std

docname: draft-ietf-asdf-sdf-protocol-mapping-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Applications and Real-Time"
workgroup: "ASDF"
keyword:
 - IoT
venue:
  group: "A Semantic Definition Format for Data and Interactions of Things"
  type: "Working Group"
  mail: "asdf@ietf.org"
  github: "ietf-wg-asdf/sdf-protocol-mapping"

author:
 - name: Rohit Mohan
   org: Cisco Systems
   street: 170 West Tasman Drive
   code: 95134
   city: San Jose
   country: USA
   email: rohitmo@cisco.com

 - name: Bart Brinckman
   org: Cisco Systems
   street: 170 West Tasman Drive
   code: 95134
   city: San Jose
   country: USA
   email: bbrinckm@cisco.com

 - name: Lorenzo Corneo
   org: Ericsson
   street: Hirsalantie 11
   code: 02420
   city: Jorvas
   country: Finland
   email: lorenzo.corneo@ericsson.com

normative:
  RFC8610: cddl
  RFC9880: sdf
  RFC9944: scim-devices
  BLE70:
    title: "Bluetooth Core Specification Version 7.0"
    author:
      org: Bluetooth SIG
    date: 2026-11-02
    target: https://www.bluetooth.com/specifications/specs/core-specification-7-0/
  ZigbeeR232:
    title: "Zigbee Specification"
    author:
      org: Connectivity Standards Alliance
    date: 2025-11-10
    seriesinfo:
      CSA: Document 05-3474-23 (Revision R23.2)
    target: https://csa-iot.org/wp-content/uploads/2025/11/docs-06-3474-23-csg-zigbee-specificationR23.2_clean.pdf
  ZCL8:
    title: "Zigbee Cluster Library Specification"
    author:
      org: Connectivity Standards Alliance
    date: 2019-12
    seriesinfo:
      CSA: Document 07-5123 (Revision 8)
    target: https://csa-iot.org/wp-content/uploads/2022/01/07-5123-08-Zigbee-Cluster-Library-1.pdf

...

--- abstract

This document defines protocol mapping extensions for the Semantic Definition
Format (SDF) to enable mapping of protocol-agnostic SDF affordances to
protocol-specific operations. The protocol mapping mechanism allows SDF models
to specify how properties, actions, and events should be accessed using a
specific protocol. This document defines protocol mappings for Bluetooth Low
Energy and Zigbee, and the mechanism can be extended to other protocols such as
HTTP and CoAP. This document also describes a method to extend SCIM with an SDF
model mapping.

--- middle

# Introduction

The Semantic Definition Format (SDF) {{-sdf}} provides a protocol-agnostic way
to describe IoT devices and their capabilities through properties, actions, and
events (collectively called affordances). A device described by an SDF model, however, is
accessed over a specific communication protocol. To interact with such a device
based on its SDF model, there needs to be a mechanism to map the
protocol-agnostic SDF definitions to the protocol-specific operations that
access the device. Moreover, such a mechanism
needs to be extensible for enabling implementers to provide novel SDF protocol
mappings to expand the SDF ecosystem. SDF protocol mappings may target a variety
of protocols spanning from non-IP protocols commonly used in IoT environments,
such as {{BLE70}} and {{ZigbeeR232}}, to IP-based protocols such as HTTP
{{?RFC9110}} and CoAP {{?RFC7252}}. This document provides the required
mechanism by defining:

- The `sdfProtocolMap` quality, which allows SDF models to include
  protocol-specific mapping information attached to the protocol-agnostic
  definitions, see {{sdf-pm}}. An `sdfProtocolMap` can be applied to an SDF
  affordance, be it an `sdfProperty`, `sdfEvent` or `sdfAction`. The mapping
  enables use cases such as application gateways or multi-protocol gateways that
  translate between different IoT protocols, automated generation of
  protocol-specific implementations from SDF models, and interoperability across
  heterogeneous device ecosystems.

- Two SDF protocol mappings for Bluetooth and Zigbee protocols, see {{ble-pm}}
  and {{zigbee-pm}} respectively.

- An SDF model extension for the System for Cross-domain Identity Management
  (SCIM) {{!RFC7643}}. While SDF provides a way to describe a class
  of devices, SCIM describes a device instance. The SDF model extension for SCIM
  enables the inclusion of SDF models for the class of devices a device belongs
  to in the SCIM object, see {{scim-sdf-extension}}.

- An IANA registry for defining additional SDF protocol mappings (in addition to
  the BLE and Zigbee provided in this document), see {{iana-prot-map}}.

# Conventions and Definitions

The syntax extensions to {{-sdf}} are shown in the Concise Data Definition
Language (CDDL) {{-cddl}}, which describes their JSON representation.

{::boilerplate bcp14-tagged}

# SDF Protocol Mapping Structure {#sdf-pm}

This section defines the structure of an `sdfProtocolMap`. Because each protocol
has its own addressing model, a single SDF affordance requires a distinct
mapping per protocol. For example, BLE addresses a property as a service
characteristic, while Zigbee addresses it as an attribute in a cluster of an
endpoint.

The value of the `sdfProtocolMap` quality is a JSON object nested inside an SDF
affordance definition (`sdfProperty`, `sdfAction`, or `sdfEvent`).
Protocol-specific attributes are embedded within this object, keyed by a
protocol name registered in the IANA "SDF Protocol Mapping" registry
({{iana-prot-map}}), e.g., "ble" or "zigbee".

An implementation SHOULD ignore mappings for protocols it does not recognize or support.
A device can expose the same affordance over multiple protocols, each with its own protocol-specific mapping.
Selection among supported protocol mappings is implementation-specific.

~~~ aasvg
sdfProperty / sdfAction / sdfEvent
  |
  +-----> sdfProtocolMap
            |
            +-----> ble
            |        |
            |        +--> BLE-specific mapping
            |
            +-----> zigbee
            |        |
            |        +--> Zigbee-specific mapping
            |
            +-----> ...
~~~
{: #protmap title="SDF Protocol Mapping Structure"}

Value encoding, scaling, and unit conversion are outside the scope of this document; the encoding can optionally be identified using the `contentFormat` quality defined in {{Section 4.7 of -sdf}}.

## SDF Extension Points

The `sdfProtocolMap` quality is introduced into SDF affordance definitions
through the extension points defined in the formal syntax of {{Appendix
A of -sdf}}. For each affordance type, an `sdfProtocolMap` entry is added
via the corresponding CDDL group socket. The contents of the
`sdfProtocolMap` object are in turn extensible through a
protocol-mapping-specific group socket.

A protocol can choose to extend only the affordance types that are applicable to
it. For example, the BLE protocol mapping defines extensions for properties and
events but not for actions.

### Property Extension {#property-extension}

The `$$SDF-EXTENSION-PROPERTY` group socket in the `propertyqualities`
rule of {{Appendix A of -sdf}} is used to add protocol mapping to
`sdfProperty` definitions:

~~~ cddl
{::include-fold cddl/sdf-property-protocol-map.cddl}
~~~
{: #sdf-prop-ext title="SDF Property Extension Point for Protocol Mapping"}

The generic `property-protocol-map` ({{sdf-prop-ext}}) captures the common
structure of property protocol mappings. The `name` parameter is the protocol
name and `props` is the protocol-specific map of attributes. A protocol can
provide either:

- A single mapping that applies to both read and write operations, or
- Separate `read` and `write` mappings when the protocol uses different
  attributes for each direction.

To keep these two forms unambiguous, the protocol-specific attribute map
(the `props` type) MUST NOT define members named `read` or `write`.

To extend `$$SDF-PROPERTY-PROTOCOL-MAP` for a new protocol (e.g.,
"new-protocol"), implementers MUST use the `property-protocol-map` generic with
the protocol name and a map type defining the protocol-specific attributes.

The protocol `name` (e.g., "new-protocol") MUST be
registered in the IANA registry defined in {{iana-prot-map}}.

For a fictitious "new-protocol" that uses the same attributes for both read
and write operations, the generic invocation could be defined as:

~~~ cddl
$$SDF-PROPERTY-PROTOCOL-MAP //= (
  property-protocol-map<"new-protocol", new-protocol-property, new-protocol-property, new-protocol-property>
)

new-protocol-property = {
  attributeA: text,
  attributeB: uint
}
~~~
{: post="fold" #prop-ext-example title="Example Property Protocol Map Extension"}

An SDF model using a single mapping for both read and write operations
could look like:

~~~ json
{
  "sdfProperty": {
    "temperature": {
      "type": "number",
      "unit": "Cel",
      "sdfProtocolMap": {
        "new-protocol": {
          "attributeA": "temperature-service",
          "attributeB": 1
        }
      }
    }
  }
}
~~~
{: post="fold" #prop-ext-json-example title="Example Property Protocol Map with a Single Mapping"}

An SDF model using separate read and write mappings could look like:

~~~ json
{
  "sdfProperty": {
    "temperature": {
      "type": "number",
      "unit": "Cel",
      "sdfProtocolMap": {
        "new-protocol": {
          "read": {
            "attributeA": "temperature-read-service",
            "attributeB": 1
          },
          "write": {
            "attributeA": "temperature-write-service",
            "attributeB": 2
          }
        }
      }
    }
  }
}
~~~
{: post="fold" #prop-ext-rw-json-example title="Example Property Protocol Map with Separate Read and Write Mappings"}

When a protocol instead uses different attributes for read and write
operations, the `read-props` and `write-props` type parameters can be
given distinct types:

~~~ cddl
$$SDF-PROPERTY-PROTOCOL-MAP //= (
  property-protocol-map<"new-protocol", new-protocol-property, new-protocol-property-read, new-protocol-property-write>
)

new-protocol-property-read = {
  attributeA: text
}

new-protocol-property-write = {
  attributeA: text,
  attributeB: uint
}
~~~
{: post="fold" #prop-ext-rw-types-example title="Example Property Protocol Map Extension with Distinct Read and Write Attribute Types"}

An SDF model using this extension could look like:

~~~ json
{
  "sdfProperty": {
    "temperature": {
      "type": "number",
      "unit": "Cel",
      "sdfProtocolMap": {
        "new-protocol": {
          "read": {
            "attributeA": "temperature-read-service"
          },
          "write": {
            "attributeA": "temperature-write-service",
            "attributeB": 2
          }
        }
      }
    }
  }
}
~~~
{: post="fold" #prop-ext-rw-types-json-example title="Example Property Protocol Map with Distinct Read and Write Attributes"}

### Action Extension {#action-extension}

The `$$SDF-EXTENSION-ACTION` group socket in the `actionqualities`
rule of {{Appendix A of -sdf}} is used to add protocol mapping to
`sdfAction` definitions:

~~~ cddl
{::include-fold cddl/sdf-action-protocol-map.cddl}
~~~
{: #sdf-action-ext title="SDF Action Extension Point for Protocol Mapping"}


Actions use a simpler structure than properties, as they do not require the
read/write distinction. To extend `$$SDF-ACTION-PROTOCOL-MAP` for a new
protocol, implementers MUST add a group entry that maps the protocol name to the
protocol-specific attributes. For example, an extension for a fictitious
"new-protocol" could be defined as:

~~~ cddl
$$SDF-ACTION-PROTOCOL-MAP //= (
  "new-protocol": new-protocol-action
)

new-protocol-action = {
  commandID: uint
}
~~~
{: post="fold" #action-ext-example title="Example Action Protocol Map Extension"}

An SDF model using this extension could look like:

~~~ json
{
  "sdfAction": {
    "reset": {
      "sdfProtocolMap": {
        "new-protocol": {
          "commandID": 42
        }
      }
    }
  }
}
~~~
{: post="fold" #action-ext-json-example title="Example Action Protocol Map in JSON"}

### Event Extension {#event-extension}

The `$$SDF-EXTENSION-EVENT` group socket in the `eventqualities`
rule of {{Appendix A of -sdf}} is used to add protocol mapping to
`sdfEvent` definitions:

~~~ cddl
{::include-fold cddl/sdf-event-protocol-map.cddl}
~~~
{: #sdf-event-ext title="SDF Event Extension Point for Protocol Mapping"}

Events follow the same simple pattern as actions. To extend
`$$SDF-EVENT-PROTOCOL-MAP` for a new protocol, implementers MUST add a group entry
that maps the protocol name to the protocol-specific attributes. For example, an
extension for a fictitious "new-protocol" could be defined as:

~~~ cddl
$$SDF-EVENT-PROTOCOL-MAP //= (
  "new-protocol": new-protocol-event
)

new-protocol-event = {
  eventID: uint
}
~~~
{: post="fold" #event-ext-example title="Example Event Protocol Map Extension"}

An SDF model using this extension could look like:

~~~ json
{
  "sdfEvent": {
    "alert": {
      "sdfProtocolMap": {
        "new-protocol": {
          "eventID": 3
        }
      }
    }
  }
}
~~~
{: post="fold" #event-ext-json-example title="Example Event Protocol Map in JSON"}

## Reusing Protocol Mappings {#reuse}

Affordances often share most of their protocol mapping, e.g., when several Zigbee
attributes are reached through the same endpoint and application profile. The
`sdfRef` quality ({{Section 4.4 of -sdf}}) can then be used to base one affordance
definition on another and patch only the differing protocol attributes; a `null`
value removes an inherited one. A definition (e.g., `sdfProperty`) intended only for
such reuse can be placed at the top level of the SDF model ({{Section 3.4 of -sdf}}),
where it does not declare an affordance of any `sdfObject`.

For example, with two Zigbee attributes on the same endpoint and profile:

~~~ json
{
  "sdfProperty": {
    "zigbeeTemperatureAttributeBase": {
      "type": "number",
      "unit": "Cel",
      "sdfProtocolMap": {
        "zigbee": {
          "endpointID": 1,
          "profileID": 260,
          "clusterID": 1026,
          "attributeID": 0,
          "attributeType": 41
        }
      }
    }
  },
  "sdfObject": {
    "sensor": {
      "sdfProperty": {
        "temperature": {
          "sdfRef": "#/sdfProperty/zigbeeTemperatureAttributeBase"
        },
        "humidity": {
          "sdfRef": "#/sdfProperty/zigbeeTemperatureAttributeBase",
          "unit": "%RH",
          "minimum": 0,
          "sdfProtocolMap": {
            "zigbee": {
              "clusterID": 1029,
              "attributeType": 33
            }
          }
        }
      }
    }
  }
}
~~~
{: post="fold" #reuse-json-example title="Reusing a Protocol Mapping via sdfRef"}

The JSON example above uses the decimal equivalents of the Zigbee hexadecimal
identifiers: `1026` for cluster ID `0x0402` and `260` for profile ID `0x0104`.

`humidity` adds a `minimum` of its own and restates only the two Zigbee attributes
that differ, `clusterID` and `attributeType`; `endpointID`, `profileID`, and
`attributeID` come from the base. Adding `"profileID": null` there would drop the
profile instead of inheriting it.

The CDDL here describes resolved models ({{Section 4.4.1 of -sdf}}) and does not admit
`sdfRef` inside the protocol-specific attribute maps. A definition supplying only the
differing attributes therefore conforms to this specification only once `sdfRef` has
been resolved. The referenced definition remains part of the resolved model, so it has
to carry a complete and valid protocol mapping.

# Registered Protocol Mappings

This section defines the protocol mappings registered by this document.

## BLE {#ble-pm}

The BLE protocol mapping allows SDF models to specify how properties and events
should be accessed using Bluetooth Low Energy (BLE) protocol {{BLE70}}. The
mapping includes details such as service IDs and characteristic IDs that are
used to access the corresponding SDF affordances.

### Properties

For `sdfProperty`, the BLE protocol mapping structure is defined as follows:

~~~ cddl
{::include-fold cddl/ble-protocol-map.cddl}
~~~
{: #blemap1 title="CDDL definition for BLE Protocol Mapping for sdfProperty"}

Where:

- `serviceID` is the BLE service ID that corresponds to the SDF property.
- `characteristicID` is the BLE characteristic ID that corresponds to the SDF property.

For example, a BLE protocol mapping for a temperature property:

~~~ json
{
  "sdfProperty": {
    "temperature": {
      "sdfProtocolMap": {
        "ble": {
          "serviceID": "00001809-0000-1000-8000-00805f9b34fb",
          "characteristicID": "00002a1c-0000-1000-8000-00805f9b34fb"
        }
      }
    }
  }
}
~~~
{: post="fold"}

For example, a device-specific thermostat service can expose a temperature
setpoint through separate characteristics for reading and writing:

~~~ json
{
  "sdfProperty": {
    "temperatureSetpoint": {
      "sdfProtocolMap": {
        "ble": {
          "read": {
            "serviceID": "299ae7ce-3473-40f5-b4c9-189bae2a2a61",
            "characteristicID": "9c1e22c1-92c8-48e0-9c40-64ed1b302c64"
          },
          "write": {
            "serviceID": "299ae7ce-3473-40f5-b4c9-189bae2a2a61",
            "characteristicID": "de5414d8-95e6-42f5-a5a0-0029c41a4f33"
          }
        }
      }
    }
  }
}
~~~
{: post="fold"}

### Events

For `sdfEvent`s, the BLE protocol mapping structure is similar to
`sdfProperties`, but it MUST additionally include at least the `type` of
the event.

~~~ cddl
{::include-fold cddl/ble-event-map.cddl}
~~~
{: #blemap2 title="BLE Protocol Mapping for sdfEvents"}

Where:

- `type` specifies the type of BLE event, such as "gatt" for GATT events,
  "advertisements" for advertisement events, or "connection_events" for
  connection-related events.
- `serviceID` and `characteristicID` identify the GATT service and
  characteristic. They MUST be present when `type` is `"gatt"`, and MUST be
  absent when `type` is `"advertisements"` or `"connection_events"`.

For example, a BLE event mapping for a heart rate measurement event:

~~~ json
{
  "sdfEvent": {
    "heartRate": {
      "sdfProtocolMap": {
        "ble": {
          "type": "gatt",
          "serviceID": "0000180d-0000-1000-8000-00805f9b34fb",
          "characteristicID": "00002a37-0000-1000-8000-00805f9b34fb"
        }
      }
    }
  }
}
~~~
{: post="fold"}

Here is an example of an `isPresent` event using BLE advertisements:

~~~ json
{
  "sdfEvent": {
    "isPresent": {
      "sdfProtocolMap": {
        "ble": {
          "type": "advertisements"
        }
      }
    }
  }
}
~~~
{: post="fold"}

## Zigbee {#zigbee-pm}

The Zigbee protocol mapping allows SDF models to specify how properties,
actions, and events should be accessed using the Zigbee protocol {{ZigbeeR232}}.
The mapping includes details such as cluster IDs and attribute IDs that are used
to access the corresponding SDF affordances.

The CDDL ranges for Zigbee fields reflect their unsigned wire widths.
Implementations MUST reject mappings with integer values outside those ranges
before converting them to Zigbee fields. Conversions MUST preserve the exact
value without truncation or wraparound. Implementations MUST also check that
the values are valid for the mapped operation under {{ZigbeeR232}} and {{ZCL8}}.

### Properties

An `sdfProperty` is mapped to a Zigbee cluster attribute. The Zigbee property
protocol mapping structure is defined as follows:

~~~ cddl
{::include-fold cddl/zigbee-protocol-map.cddl}
~~~
{: #zigmap1 title="CDDL definition for Zigbee Protocol Mapping for sdfProperty"}

Where:

- `endpointID` is the Zigbee endpoint ID that corresponds to the SDF property.
- `clusterID` is the Zigbee cluster ID that corresponds to the SDF property.
- `attributeID` is the Zigbee attribute ID that corresponds to the SDF property.
- `attributeType` is the Zigbee data type of the attribute, as defined by the Zigbee Cluster Library {{ZCL8}}.
- `profileID` is the Zigbee application profile ID (optional). If not provided, it defaults to the Home Automation profile (0x0104), which is the default application profile defined in {{ZigbeeR232}}.
- `manufacturerCode` is the Zigbee manufacturer code of the attribute (optional).

For example, a Zigbee protocol mapping for a temperature property may look as
follows:

~~~ json
{
  "sdfProperty": {
    "temperature": {
      "sdfProtocolMap": {
        "zigbee": {
          "endpointID": 1,
          "clusterID": 1026,
          "attributeID": 0,
          "attributeType": 41,
          "profileID": 260
        }
      }
    }
  }
}
~~~
{: post="fold"}

### Events

An `sdfEvent` is mapped to a Zigbee cluster event such as attribute reporting,
a device-initiated write to an attribute on the gateway, or a cluster command.
The Zigbee event protocol mapping structure is defined as follows. The
`"attribute_reporting"` and `"write_event"` variants reuse the
`zigbee-property` definition from {{zigmap1}} to identify the underlying
Zigbee attribute:

~~~ cddl
{::include-fold cddl/zigbee-event-map.cddl}
~~~
{: #zigmap-event title="CDDL definition for Zigbee Protocol Mapping for sdfEvents"}

Where:

- `type` is the type of Zigbee event. It MUST be one of:
  - `"attribute_reporting"`: the event is triggered by Zigbee attribute
    reporting.
  - `"write_event"`: the event is triggered by the device writing to an
    attribute on the gateway.
  - `"connection_events"`: the event is triggered when a Zigbee end device
    joins or leaves the Zigbee network.
  - `"cluster_command"`: the event is triggered by a ZCL cluster-specific
    command.
- `endpointID`, `clusterID`, `attributeID`, `attributeType`, `profileID`, and
  `manufacturerCode` have the same meaning as described for `sdfProperty` in
  {{zigmap1}}. When `type` is `"attribute_reporting"` or `"write_event"`,
  `endpointID`, `clusterID`, `attributeID`, and `attributeType` MUST be present;
  `profileID` and `manufacturerCode` are optional. All six fields MUST be
  absent when `type` is `"connection_events"`.
- For `"cluster_command"`, `endpointID` identifies the originating Zigbee end
  device's source endpoint, `clusterID` identifies the cluster, and `commandID`
  identifies the cluster-specific command. `direction` identifies the ZCL
  command direction and MUST be present. It cannot be inferred from the
  coordinator role: the gateway can be either the ZCL client or the ZCL server.
  `profileID` and `manufacturerCode` have the same meaning as in {{zigmap1}}.
- `minReportingInterval` is the minimum reporting interval in seconds
  (optional). It is the minimum time between issued attribute reports and
  only applies when `type` is `"attribute_reporting"`.
- `maxReportingInterval` is the maximum reporting interval in seconds
  (optional). It is the maximum time between issued attribute reports and
  only applies when `type` is `"attribute_reporting"`.
- `reportableChange` is the minimum change to the attribute value that triggers
  a report (optional). It only applies when `type` is `"attribute_reporting"`
  and to attributes whose `attributeType` is one of the "analog" data types
  defined by the Zigbee Cluster Library {{ZCL8}} (e.g., unsigned
  and signed integers, floating point numbers), as opposed to "discrete" data types
  (e.g., booleans, enumerations, bitmaps), for which reporting a minimum
  change is not meaningful. The value MUST be valid for the Zigbee data
  type indicated by `attributeType`.

Reporting intervals use the Configure Reporting semantics of {{ZCL8}}.
When both intervals are present and `maxReportingInterval` is between 1 and
65534 inclusive, `minReportingInterval` MUST be less than or equal to
`maxReportingInterval`. A maximum of 65535 (0xFFFF) disables reporting.
A maximum of zero disables periodic reports while retaining change-based
reporting, except that a minimum of 65535 together with a maximum of zero
restores the default reporting configuration.

For example, a Zigbee event mapping for a temperature change report:

~~~ json
{
  "sdfEvent": {
    "temperatureChange": {
      "sdfProtocolMap": {
        "zigbee": {
          "type": "attribute_reporting",
          "profileID": 260,
          "endpointID": 1,
          "clusterID": 1026,
          "attributeID": 0,
          "attributeType": 41,
          "minReportingInterval": 10,
          "maxReportingInterval": 300,
          "reportableChange": 50
        }
      }
    }
  }
}
~~~
{: post="fold"}

For example, a Zigbee switch sends an On command from its On/Off cluster client
to the gateway's On/Off cluster server:

~~~ json
{
  "sdfEvent": {
    "on": {
      "sdfProtocolMap": {
        "zigbee": {
          "type": "cluster_command",
          "profileID": 260,
          "endpointID": 1,
          "clusterID": 6,
          "commandID": 1,
          "direction": "client_to_server"
        }
      }
    }
  }
}
~~~
{: post="fold"}

Here is an example of an `isPresent` event using Zigbee connection events:

~~~ json
{
  "sdfEvent": {
    "isPresent": {
      "sdfProtocolMap": {
        "zigbee": {
          "type": "connection_events"
        }
      }
    }
  }
}
~~~
{: post="fold"}

### Actions

An `sdfAction` is mapped to a Zigbee cluster command. The Zigbee protocol
mapping structure for actions is defined as follows:

~~~ cddl
{::include-fold cddl/zigbee-action-map.cddl}
~~~
{: #zigmap2 title="CDDL definition for Zigbee Protocol Mapping for sdfAction"}

Where:

- `endpointID` is the Zigbee endpoint ID that corresponds to the SDF action.
- `clusterID` is the Zigbee cluster ID that corresponds to the SDF action.
- `commandID` is the Zigbee command ID that corresponds to the SDF action.
- `profileID` has the same meaning and default as described for `sdfProperty` in
  {{zigmap1}} (optional).
- `manufacturerCode` is the Zigbee manufacturer code of the command (optional).

For example, a Zigbee protocol mapping for the Off command (`0x00`) in the
On/Off cluster (`0x0006`):

~~~ json
{
  "sdfAction": {
    "turnOff": {
      "sdfProtocolMap": {
        "zigbee": {
          "profileID": 260,
          "endpointID": 1,
          "clusterID": 6,
          "commandID": 0
        }
      }
    }
  }
}
~~~
{: post="fold"}

# SCIM SDF Extension {#scim-sdf-extension}

While SDF provides a way to describe a device class and SCIM defines a device
instance, a method is needed to associate a mapping between an instance of a
device and its associated SDF models. To accomplish this, this document defines
a SCIM extension ({{scim-sdf-extension-schema}}) that can be used in conjunction
with {{-scim-devices}}. Implementation
of this SCIM extension is OPTIONAL and independent of the protocol mapping
functionality defined in the rest of this document. The SCIM schema attributes
used here are described in Section 7 of {{!RFC7643}}.

~~~ json
{::include-fold scim/scim-sdf-extension.json}
~~~
{: #scim-sdf-extension-schema title="SCIM SDF Extension Schema"}

Here is an example SCIM device schema extension with SDF models:

~~~ json
{
    "schemas": [
        "urn:ietf:params:scim:schemas:core:2.0:Device",
        "urn:ietf:params:scim:schemas:extension:sdf:2.0:Device"
    ],
    "id": "e9e30dba-f08f-4109-8486-d5c6a3316111",
    "displayName": "Heart Monitor",
    "active": true,
    "urn:ietf:params:scim:schemas:extension:sdf:2.0:Device": {
        "sdf": [
            "https://example.com/thermometer#/sdfThing/thermometer",
            "https://example.com/heartrate#/sdfObject/healthsensor"
        ]
    }
}
~~~
{: post="fold"}

A SCIM Device resource ({{-scim-devices}}) that uses this extension MUST
reference its SDF models through the `sdf` attribute defined above.

# Implementation Status
{:removeinrfc="true"}

This section records the status of known implementations of the
protocol defined by this specification at the time of posting of
this Internet-Draft, and is based on a proposal described in
{{?RFC7942}}.  The description of implementations in this section is
intended to assist the IETF in its decision processes in
progressing drafts to RFCs.  Please note that the listing of any
individual implementation here does not imply endorsement by the
IETF.  Furthermore, no effort has been spent to verify the
information presented here that was supplied by IETF contributors.
This is not intended as, and must not be construed to be, a
catalog of available implementations or their features.  Readers
are advised to note that other implementations may exist.

According to {{?RFC7942}}, "this will allow reviewers and working
groups to assign due consideration to documents that have the
benefit of running code, which may serve as evidence of valuable
experimentation and feedback that have made the implemented
protocols more mature.  It is up to the individual working groups
to use this information as they see fit".

## TieDie IoT

Organization: Cisco Systems, North Carolina State University

Description: Open-source implementation of a gateway and SDKs that implement the SDF Protocol Mapping for BLE.

Level of maturity: Open-source prototype

Coverage: All SDF Protocol Mappings for BLE

Version compatibility: draft-11

Licensing: Apache License, Version 2.0

URL: [](https://github.com/iot-onboarding/tiedie)

## Cisco Sensor Connect for IoT Services

Organization: Cisco Systems

Description: Commercial solution that delivers advanced BLE capabilities over Cisco Wireless infrastructure.

Level of maturity: Production

Coverage: All SDF Protocol Mappings for BLE and Zigbee

Version compatibility: draft-11

Licensing: Proprietary

# Security Considerations

The security considerations in {{Section 8 of -sdf}} apply to this document as well.
When the SCIM SDF extension is used, the considerations in {{Section 8 of -scim-devices}} also
apply.

The BLE and Zigbee mappings describe operations independently of the
protocols' security mechanisms. Authentication and authorization mechanisms
are outside the scope of this document. Before acting on a mapped operation,
including one initiated by a device, implementations MUST apply the underlying
protocol's security mechanisms, including any required peer authentication,
and enforce applicable access controls. New protocol mapping specifications
MUST preserve the underlying protocol's security requirements.

A tampered or untrusted SDF model can direct a gateway to read or write
unintended attributes or send unintended commands.
The model checks in {{Section 8 of -sdf}} apply before acting on a protocol mapping.

The `sdf` URIs in a SCIM device object may refer to untrusted resources.
Dereferencing them can expose local files or internal services, disclose
credentials, or exhaust resources. Model retrieval policies need to apply to
these URIs and any redirects. SCIM credentials need to be withheld unless
separately authorized for the retrieval destination.

SDF model references in a SCIM device object can reveal device type and
capabilities.
These device-to-model associations need the access protections described in {{Section 8 of -scim-devices}}.

BLE advertisements and BLE or Zigbee `connection_events` can reveal device
presence and, through correlation over time, users' locations or activities.
Deployments need to control access to gateway presence notifications and limit retention of stored observations.

# IANA Considerations

This section provides guidance to the Internet Assigned Numbers Authority
(IANA) regarding registration of values related to this document,
in accordance with {{!RFC8126}}.

## Protocol Mapping {#iana-prot-map}

IANA is requested to create a new registry called "SDF Protocol Mapping" in
the "Semantic Definition Format (SDF)" registry group {{!IANA.sdf}}, with the following template:

- Protocol map name, as per `sdfProtocolMap`
- Protocol name
- Description
- Reference to the specification describing the protocol mapping.

The registration policy for this registry is "Specification Required" as
defined in Section 4.6 of {{!RFC8126}}. Protocol names used as keys in the
`sdfProtocolMap` object (e.g., "ble", "zigbee") are registered in this
registry.

The specification describing a new SDF protocol mapping is expected to
include:

- A CDDL definition that extends at least one of the group sockets
  defined in this document:
  `$$SDF-PROPERTY-PROTOCOL-MAP` ({{property-extension}}),
  `$$SDF-ACTION-PROTOCOL-MAP` ({{action-extension}}), or
  `$$SDF-EVENT-PROTOCOL-MAP` ({{event-extension}}).
  Property mappings use the `property-protocol-map` generic
  ({{property-extension}}) to ensure a consistent structure.
- A description of the protocol-specific attributes introduced by the
  CDDL extension, including their semantics and how they relate to the
  underlying protocol operations.

The designated expert(s) verify that the specification meets the above
requirements, and that the protocol map name is appropriately named and
unlikely to cause confusion.

The registrant of an existing entry may request updates to that entry, subject to the same expert review.
The designated expert(s) should verify that updates preserve backward compatibility with deployed implementations, or if breaking changes are necessary, consider whether a new registry entry is more appropriate.

The following protocol mappings are described in this document:

| Protocol Map Name | Protocol Name              | Description                         | Reference                  |
|-------------------+----------------------------+-------------------------------------+----------------------------|
| ble               | Bluetooth Low Energy (BLE) | Protocol mapping for BLE devices    | This document, {{ble-pm}}    |
| zigbee            | Zigbee                     | Protocol mapping for Zigbee devices | This document, {{zigbee-pm}} |
{: #protmap-reg title="Protocol Mapping Registry"}

## SCIM Device Schema SDF Extension

IANA is requested to register the following extension in the "SCIM
Server-Related Schema URIs" registry, within the "System for Cross-domain
Identity Management (SCIM) Schema URIs" registry group {{!IANA.scim}}, as
described in {{scim-sdf-extension}}:

| URN                                                     | Description   | Resource Type | Reference                           |
|---------------------------------------------------------+---------------+---------------+-------------------------------------|
| urn:ietf:params:scim: schemas:extension: sdf:2.0:Device | SDF Extension | Device        | This document, {{scim-sdf-extension}} |
{: #iana-scim title="SCIM Device Schema SDF Extension"}

--- back

# CDDL Definition

This appendix contains the combined CDDL definitions for the SDF protocol mappings.

~~~ cddl
{::include-fold generated/combined.cddl}
~~~
{: #sdf-protocol-map-cddl
   sourcecode-name="sdf-protocol-map.cddl" sourcecode-markers="true"
   title="CDDL for SDF protocol mappings"}


# OpenAPI Definition

The following non-normative model is provided for convenience of the implementer.

~~~~~~ yaml
{::include-fold openapi/ProtocolMap.yaml}
~~~~~~
{: #protocolmapmodel
   sourcecode-name="ProtocolMap.yaml" sourcecode-markers="true"
   title="OpenAPI model"}

## Protocol map for BLE

~~~~~ yaml
{::include-fold openapi/ProtocolMap-BLE.yaml}
~~~~~
{: #protocolmapble
   sourcecode-name="ProtocolMap-BLE.yaml" sourcecode-markers="true"
   title="OpenAPI model for BLE"
}

## Protocol map for Zigbee

~~~~~ yaml
{::include-fold openapi/ProtocolMap-Zigbee.yaml}
~~~~~
{: #protocolmapzigbee
   sourcecode-name="ProtocolMap-Zigbee.yaml" sourcecode-markers="true"
   title="OpenAPI model for Zigbee"
}

## RFC Editor Note
{:removeinrfc="true"}

For all three OpenAPI models (`ProtocolMap.yaml`, `ProtocolMap-BLE.yaml`, and
`ProtocolMap-Zigbee.yaml`), please set `info.version` to `1.0.0`, change
`externalDocs.description` to `SDF Protocol Mapping`, and replace
`externalDocs.url` with `https://www.rfc-editor.org/rfc/rfcXXXX.html`, where
`XXXX` is the assigned RFC number.

# Acknowledgements
{:numbered="false"}

This document relies on SDF models described in {{-sdf}}; as such, we are
grateful to the authors of that document for putting their time and effort
into defining SDF in depth, allowing us to make use of it.
The authors are grateful to Carsten Bormann, Jan Romann, Ari Keränen, and Eliot Lear
for their reviews and contributions to this document,
in particular Jan Romann for his help with the CDDL definitions ({{sdf-protocol-map-cddl}})
and Eliot Lear for his contributions to {{scim-sdf-extension}}.
