## JSON schemas and examples
### 1. system:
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
          "dir_location",
          "size_mb",
          "num",
          "level"
        ]
    },
    "pfring": {
        "type": "object",
        "properties": {
          "threads": {
            "description": "Number of polling threads: 5",
            "type": "integer"
          },
          "core_bind_id": {
            "description": "Bind this app to a core",
            "type": "integer"
          },
          "watermark": {
            "description": "ring buffer Watermark: 100",
            "type": "integer"
          },
          "poll_wait_msec": {
            "description": "polling wait in msec: 50",
            "type": "integer"
          },
          "ring_cluster_id": {
            "description": "Cluster ID (kernel clustering):5555",
            "type": "integer"
          },
          "hw_timestamp": {
            "description": "Enable hw timestamping: no",
            "type": "string"
          },
          "strip_timestamp": {
            "description": "strip hw timestamps (if present): no",
            "type": "string"
          }
        }
    },
    "interfaces_in": {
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
    },
    "interfaces_out": {
      "type": "array",
      "properties": {
        "name": {
          "description": "Interface Name",
          "type": "string"
        }
      },
      "required": [
        "name"
      ]
    }
  },
  "required": [
    "version",
    "log",
    "interfaces_in",
    "interfaces_out"
  ]
}

```
example:
```
{
  "version": "1.0.1",
  "log": {
    "dir_location": "/tmp/ipps",
    "size_mb": 10,
    "num": 5,
    "level": "debug"
    },
  "pfring": {
    "threads": 3,
    "core_bind_id":1,
    "watermark": 10,
    "poll_wait_msec":100,
    "ring_cluster_id":55,
    "hw_timestamp":"no",
    "strip_timestamp":"yes"
   },
  "interfaces_in": [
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
  ],
  "interfaces_out": [
    {
      "name": "eth2"
    }
  ]
}
```