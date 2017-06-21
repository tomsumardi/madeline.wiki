## JSON schemas and examples
### 1. IPPS:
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
    "threads": {
        "description": "Number of polling threads: 1",
        "type": "integer"
    },
    "interfaces_in": {
        "type": "object",
        "properties": {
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
            },
            "name": {
                "type": "array",
                "items": {
                    "type": "string"
                },
                "minItems": 1,
                "uniqueItems": true
            }
        },
        "required": [
            "core_bind_id",
            "watermark",
            "poll_wait_msec",
            "ring_cluster_id",
            "pcap_filters",
            "l3_blacklists",
            "name"
        ]
    },
    "interfaces_out": {
        "type": "object",
        "properties": {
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
            "name": {
                "type": "array",
                "items": {
                    "type": "string"
                },
                "minItems": 1,
                "uniqueItems": true
            }
        },
        "required": [
            "core_bind_id",
            "watermark",
            "poll_wait_msec",
            "ring_cluster_id",
            "name"
        ]
    }
  },
  "required": [
    "version",
    "threads",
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
  "threads": 1,
  "interfaces_in": {
    "direction": "rx",
    "core_bind_id":1,
    "watermark": 100,
    "poll_wait_msec":10,
    "ring_cluster_id":55,
    "pcap_filters": [
      "tcp port 80",
      "udp port 80"
    ],
    "l3_blacklists": [
      "192.168.56.2",
      "192.168.56.3"
    ],
    "name": ["enp0s3"]
   },
   "interfaces_out": {
    "direction": "tx",
    "core_bind_id":2,
    "watermark": 1000,
    "poll_wait_msec":100,
    "ring_cluster_id":80,
      "name": ["enp0s9"]
   }
}
```
### 1. PPP:
schema:
```
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "Component",
  "description": "Packet Payload Processing",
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
    "threads": {
        "description": "Number of polling threads: 1",
        "type": "integer"
    },
    "interfaces_in": {
        "type": "object",
        "properties": {
            "watermark": {
                "description": "ring buffer Watermark: 100",
                "type": "integer"
            },
            "poll_wait_msec": {
                "description": "polling wait in msec: 50",
                "type": "integer"
            },
            "pcap_filters": {
                "type": "array",
                "items": {
                    "type": "string"
                },
                "minItems": 1,
                "uniqueItems": true
            },
            "name": {
                "type": "array",
                "items": {
                    "type": "string"
                },
                "minItems": 1,
                "uniqueItems": true
            }
        },
        "required": [
            "watermark",
            "poll_wait_msec",
            "pcap_filters",
            "name"
        ]
    },
    "plugins": {
        "type": "array",
        "items": {
            "type": "object",
            "properties": {
                "type": {
                    "description": "type of plugin",
                    "type": "string"
                },
                "operation": {
                    "description": "operations: active or passive",
                    "type": "string"
                },
                "services": {
                    "type": "array",
                    "items": {
                        "type": "object",
                        "properties": {
                            "name": {
                                "description": "name of the service",
                                "type": "string"
                            },
                            "l3_ipaddr": {
                                "type": "array",
                                "items": {
                                    "type": "string"
                                }
                            },
                            "l4_port": {
                                "type": "array",
                                "items": {
                                    "type": "string"
                                }
                            },
                            "url_regex": {
                                "type": "array",
                                "items": {
                                    "type": "string"
                                }
                            },
                            "header_regex": {
                                "type": "array",
                                "items": {
                                    "type": "string"
                                }
                            },
                            "body_regex": {
                                "type": "array",
                                "items": {
                                    "type": "string"
                                }
                            }
                        }
                    },
                    "minItems": 1,
                    "uniqueItems": true
                }
            },
            "required": [
                "type",
                "operation"
            ]
        }
    }
  },
  "required": [
    "version",
    "threads",
    "log",
    "interfaces_in"
  ]
}
```
example:
```
{
  "version": "1.0.0",
  "log": {
    "dir_location": "/tmp/phs",
    "size_mb": 10,
    "num": 5,
    "level": "debug"
  },
  "threads": 1,
  "interfaces_in": {
    "direction": "rx",
    "watermark": 100,
    "poll_wait_msec": 10,
    "pcap_filters": [
      "tcp port 80",
      "udp port 80"
    ],
    "name": [
      "enp0s3"
    ]
  },
  "plugins": [
    {
      "type": "http",
      "operation": "active",
      "services": [
        {
          "name": "hbo",
          "l3_ipaddr": [],
          "l4_port": [
            "80"
          ],
          "url_regex": [],
          "header_regex": [],
          "body_regex": []
        }
      ]
    },
    {
      "type": "null",
      "operation": "none"
    }
  ]
}
```