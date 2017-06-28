# RX TX Abstraction Layer (RXTXAL)

##### Version 0.1, Author Tom Sumardi
##### TODO
- References,

## Table of Contents
1. [Introduction](#Introduction)
2. [Conventions/Requirements](#Conventions/Requirements)
3. [Abbreviations](#Abbreviations)
4. [Summary](#Summary)
5. [Components](#Components)
6. [Component descriptions](#Componentdescriptions)
6. [Use Case](#UseCase)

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
The purpose for creating RXTXAL library is to abstract underneath DPI, IPC or other new libraries and since the information being passed is RAW packet therefore having abstraction library will give application layer the flexibility in terms of data passing methods, which enables each application to be entirely standalone. Most DPI library comes with filtering and load balancing on particular channel either be RX or TX line while IPC library lacks this feature as the purpose is strictly for data passing. Perhaps in the future, additional wrapper can be written to perform load balancing and filtering on IPC channel to mimic DPI library but for now IPC will only perform data passing while filtering and load balancing being done through DPI library.

Few similarities between DPI and IPC to name the few in terms of communication channel features such as:
- both provide a way to communicate either between processes, Virtual Machines or physical machines with 
IPC having the limitation of providing inter-process communication only.
- both having receive (rx) or transfer (tx) line with slightly different communication channel.
- both perform queuing operations either in NIC or kernel.

Few differences between DPI and IPC to name the few in terms of DPI vs IPC features such as:
- DPI is built to perform filtering while IPC filtering must be done manually
- DPI is built for load balancing and clustering while IPC filtering must be done manually

Since IPC is more of queueing and data-passing, the user will have to select either to use DPI or IPC libraries with IPC.

Note: 
- This library will go through few iterations to make the API more generic.
- The goal is not to make everything generic but to reach the goal of commonality for packet processing.
- in the future, additional wrapper can be written to perform load balancing and filtering on IPC channel to mimic DPI library.
- new abstraction can be added such as straight through access to the kernel if need be.

## Components <a name="Components"></a>

![](https://github.com/tomsumardi/madeline/blob/master/design/diagrams/rxtxal/RXTXAL_stack.png)

                                  Figure 1 (component stack)

based on RXTXAL stack, packets leave/arrive from/to physical device, which is noted by logical port name. The packets might traverse through kernel (copied from one buffer to another) or DMAd (Direct Memory Accessed) and mmap (memory mapped) straight to the user space in this case it does not matter as the operation is being hidden and abstracted by Hardware abstraction layer (HAL) such as PF_RING or Intel DPDK library. The key to DPI abstraction API that it provides another thin layer of abstraction where it does not really matter what DPI or IPC library being used. As far as the user's concerned, just another communication channel with load balancing capability. 

## Component descriptions <a name="Componentdescriptions"></a>

### 1.DPI abstraction layer API
### 2.IPC abstraction layer API
### 3.other or straight through API

## Use Case <a name="UseCase"></a>
### DPI - IPPS communication with PPP
![](https://github.com/tomsumardi/madeline/blob/master/design/diagrams/ipps/ipps_fig1.png)

                                  Figure 2 (packet flow)

IPPS will be launched as daemon that pulls packets from SKB using pfring based on interface name within kernel space. First filtering being done on the packet layer by specifying libpcap filter syntax at the kernel level. After the packets are pulled, the packets go through series of filters. A load balancer is also added to load balance the packets per flow based on 4 tuples (src/dst MAC address, src/dst IP address). For example, any interesting packets will be passed from one pipeline to the next from IPPS to PPP. Any uninteresting packets are ignored.
