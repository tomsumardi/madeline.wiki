# RX TX Abstraction Layer (RXTXAL)

##### TODO
- References,

## Table of Contents
1. [Introduction](#Introduction)
2. [Conventions/Requirements](#Conventions/Requirements)
3. [Abbreviations](#Abbreviations)
4. [Summary](#Summary)
5. [Components](#Components)
6. [Component descriptions](#Componentdescriptions)
7. [Use Case](#UseCase)

## Introduction <a name="introduction"></a>
This documentation intended to serve the purpose of giving detail level architecture description. 

## Conventions/Requirements <a name="Convention/Requirements"></a>
- Performance bound
- Abstraction layer to Deep Packet Inspection (DPI) libraries such as DPDK and PF_RING
- Abstraction layer to Inter Process Communication (IPC) libraries such ZeroMQ
- Abstraction layer to other new libraries such as straight through access to kernel socket if need be
- fundamental communication methods between application layer processes
- use case: DPI-IPPS communication with PPP

## Abbreviations <a name="Abbreviations"></a>
TBD

## Summary <a name="Summary"></a>
The purpose for creating RXTXAL library is to abstract underneath DPI, IPC or other new libraries and since the information being passed as RAW packet therefore having abstraction library will give application layer the flexibility in terms of data passing methods, which enables each application to be entirely standalone. Most DPI library comes with filtering and load balancing on particular channel either be RX or TX line while IPC library lacks this feature as the purpose is strictly for data passing. Perhaps in the future, additional wrapper can be written to perform load balancing and filtering on IPC channel to mimic DPI library but for now IPC will only perform data passing while filtering and load balancing being done through DPI library.

Few similarities between DPI and IPC to name the few in terms of communication channel features such as:
- both provide a way to communicate either between processes, Virtual Machines or physical machines with 
IPC having the limitation of providing inter-process communication only.
- both having receive (rx) or transfer (tx) line with slightly different communication channel.
- both perform queuing operations either in NIC or kernel.

Few differences between DPI and IPC to name the few in terms of DPI vs IPC features such as:
- DPI is built to perform filtering while IPC filtering must be done manually
- DPI is built for load balancing and clustering while IPC load balancing and clustering must be done manually
- IPC can be used for simulation purpose

Since IPC is more of queueing and data-passing, the user will have to select either to use DPI or IPC libraries.

Note: 
- This library will go through few iterations to make the API more generic.
- The goal is not to make everything generic but to reach the goal of commonality for packet processing.
- in the future, additional wrapper can be written to perform load balancing and filtering on IPC channel to mimic DPI library.
- new abstraction can be added such as straight through access to the kernel if need be.

## Components <a name="Components"></a>

![](https://github.com/tomsumardi/madeline/blob/master/design/diagrams/rxtxal/RXTXAL_stack.png)

                                  Figure 1 (component stack)

based on RXTXAL stack, packets leave/arrive from/to physical device, which is noted by logical port name. The packets might traverse through kernel (copied from one buffer to another) or DMAd (Direct Memory Accessed) and mmap (memory mapped) straight to the user space in this case it does not matter as the operation is being hidden and abstracted by Hardware abstraction layer (HAL) such as PF_RING or Intel DPDK library. The key to DPI abstraction API that it provides another thin layer of abstraction where it does not really matter what DPI or IPC library being used. As far as the user's concerned, just another communication channel with load balancing capability. 

RXTXAL adapter abstraction class:
```
// abstract adapter class
class rxtxInterface
{
  public:
    // Specific operation, function pointer
    virtual rxtxal_pkthdr* getPktHeader() = 0;
    // Default operations
    virtual MSTS    open(u_int bufSize) = 0;
    virtual int     write_rx(void* pBuffer, u_int size) = 0;
    virtual int     write_tx(void* pBuffer, u_int size) = 0;
    virtual int     read_rx(void* pBuffer, u_int bufSize) = 0;
    virtual int     read_tx(void* pBuffer, u_int bufSize) = 0;
    virtual MSTS    flush_rx() = 0;
    virtual MSTS    flush_tx() = 0;
    virtual MSTS    close_rx() = 0;
    virtual MSTS    close_tx() = 0;
    virtual u_char  isWaitForPacket() = 0;
    virtual void    printPacket(int32_t tzone, void* pBuffer) = 0;
    virtual Value&  getConfigValue(char* field) = 0;
    // destructor
    virtual ~rxtxInterface(){}
};
```

## Component descriptions <a name="Componentdescriptions"></a>

### 1.DPI abstraction layer API
DPI abstraction layer will be perform filtering, load-balancing, QinQ VLAN stacking and Layer 3 and filtering  on multiple logical interfaces. 

Below example illustrates DPI I/O driver:
- receiving packets from interface enp0s3 on rx-line 
- sending packets to enp0s9 on tx-line
- binding the interface to process core with binding id
- load-balancing can be done within NIC or kernel by specifying cluster id, which load balance the packet traffic.
- pushing and popping QinQ VLAN tag
- filtering on Layer 3 and 4

```
{
...
  "io_drivers": {
      "dpi_input": {
        "direction": "rx",
        "core_bind_id":1,
        "watermark": 100,
        "poll_wait_msec":10,
        "ring_cluster_id":55,
        "intf_names": ["enp0s3"],
        "qinq_vlan_push": {
          "tpid": "0x8100",
          "pcp": 4,
          "dei": 0,
          "vid": 254
        },
        "pcap_filters": [
          "tcp port 80",
          "udp port 80"
        ]
      },
      "dpi_output": {
        "direction": "tx",
        "core_bind_id":2,
        "watermark": 1000,
        "poll_wait_msec":100,
        "ring_cluster_id":80,
        "intf_names": ["enp0s9"],
        "qinq_vlan_pop": {
          "tpid": "0x8100",
          "pcp": 4,
          "dei": 0,
          "vid": 254
        }
      }
  }
...
}
```
### 2.IPC abstraction layer API
TBD

### 3.Straight-through API
Straight-through can be used to communicate with 3rd party solutions such as ceph, open-stack, etc directly. It can be mixed match with DPI.

Below example illustrates DPI/Straight-through mix I/O driver:
- receiving packets on enp0s3 rx-line, binding the interface to process core with binding id and load-balancing can be done within NIC or kernel by specifying cluster id, which load balance the packet traffic, pushing and popping QinQ VLAN tag, etc
- sending packets to 3rd party solution through kernel socket

```
{
...
  "io_drivers": {
      "dpi_input": {
        "direction": "rx",
        "core_bind_id":1,
        "watermark": 100,
        "poll_wait_msec":10,
        "ring_cluster_id":55,
        "intf_names": ["enp0s3"]
      },
      "st_output": {
        "name": "libceph"
      }
  },
...
}
```

## Use Case <a name="UseCase"></a>
### DPI - IPPS communication with PPP
![](https://github.com/tomsumardi/madeline/blob/master/design/diagrams/ipps/ipps_fig1.png)

                                  Figure 2 (packet flow)

Note: above example goes through kernel instead of physical NIC.
IPPS will be launched as daemon that pulls packets from SKB using pfring based on interface name within kernel space. First filtering being done on the packet layer by specifying libpcap filter syntax (ex: berkeley packet filter) at the kernel level. After the packets are pulled, the packets go through series of filters. A load balancer is also added to load balance the packets per flow based on 4 tuples (src/dst MAC address, src/dst IP address). For example, any interesting packets will be passed from one pipeline to the next from IPPS to PPP. Any uninteresting packets are ignored.

### Code Location:
https://github.com/tomsumardi/madeline/tree/master/components/etc/cpp/rxtxal/src
https://github.com/tomsumardi/madeline/tree/master/components/etc/cpp/mutil/src
