## JSON schemas and examples
### 1. system:
schema:
```
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "System Config",
  "description": "system configuration",
  "type": "object",
  "properties": {
    "version": {
      "description": "The unique version of system configuration",
      "type": "string"
    },
    "ipps": {
      "type": "object",
      "properties": {
          "pktproc_threads": {
            "description": "Interface Name",
            "type": "integer"
          },
          "log": {
            "type": "object",
            "properties": {
              "dir_location": {
                "description": "directory location",
                "type": "string"
              },
              "size_mb": {
                "description": "size in mb",
                "type": "integer"
              },
              "num": {
                "description": "number of log rotate",
                "type": "integer"
              },
              "level": {
                "description": "trace,debug,info,warn,error,crit,off",
                "type": "string"
              }
            },
            "required": [
              "location",
              "size_mb",
              "num",
              "level"
            ]
          }
      },
      "required": [
        "pktproc_threads"
      ]
    }
  },
  "required": [
    "version",
    "ipps"
  ]
}
```
example:
```
{
    "version": "1.0.0",
    "ipps": {
        "pktproc_threads": 3,
        "log": {
            "dir_location": "/tmp/ipps",
            "size_mb": 10,
            "num": 5,
            "level": "debug"
        }
    }
}
```
### 2. IPPS:
schema:
```
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "Component",
  "description": "Packet Processing Service",
  "type": "object",
  "properties": {
    "version": {
      "description": "The unique version of component",
      "type": "string"
    },
    "interfaces": {
      "type": "array",
      "properties": {
        "name": {
          "description": "Interface Name",
          "type": "string"
        },
        "mode": {
          "description": "Interface mode (tx/rx/txrx)",
          "type": "string"
        },
        "pcap_filters": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "minItems": 1,
          "uniqueItems": true
        },
        "l3_blacklists": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "minItems": 0,
          "uniqueItems": true
        }
      },
      "required": [
        "name",
        "mode",
        "pcap_filters"
      ]
    }
  },
  "required": [
    "version",
    "interfaces"
  ]
}
```
example:
```
{
  "version": "1.0.0",
  "interfaces": [
    {
      "name": "eth0",
      "direction": "rx",
      "pcap_filters": [
        "tcp port 80",
        "udp port 80"
      ],
      "l3_blacklists": [
        "192.168.56.2",
        "192.168.56.3"
      ]
    },
    {
      "name": "eth1",
      "direction": "tx",
      "pcap_filters": [
        "tcp port 8080",
        "udp port 8080"
      ],
      "l3_blacklists": [
        "192.168.57.2",
        "192.168.57.3"
      ]
    }
  ]
}
```