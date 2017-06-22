# Interface Packet Processing Service (IPPS)

## Under Construction

##### Version 0.1, Author Tom Sumardi
##### TODO
- References,
- REST API,
- Communication handshakes

## Table of Contents
1. [Introduction](#Introduction)
2. [Conventions/Requirements](#Conventions/Requirements)
3. [Abbreviations](#Abbreviations)
4. [Summary](#Summary)
5. [Components](#Components)
6. [Component descriptions](#Componentdescriptions)
7. [Communication handshakes](#Communicationhandshakes)

##Introduction <a name="introduction"></a>
This documentation intended to serve the purpose of giving detail level architecture description. 

## Conventions/Requirements <a name="Convention/Requirements"></a>
- Performance bound
- IPPS operation will involve partial kernel and user space
- Bidirectional communication interface from MS to IPPS will be through AMQP
- Unidirectional communication interface from IPPS to PPP will be through RXTXAL

## Abbreviations <a name="Abbreviations"></a>
TBD

## Summary <a name="Summary"></a>

![](https://github.com/tomsumardi/madeline/blob/master/design/diagrams/ipps/ipps_fig1.png)

                                  Figure 1 (packet flow)

IPPS will be 


IPPS will be launched as a process that pulls packets from SKB using pfring based on interface name within kernel space. First filtering being done on the packet layer by specifying libpcap filter syntax at the kernel level. After the packets are pulled, the packets go through series of filters on the user space. A load balancer is also added to load balance the packets per flow based on 4 tuples (src/dst MAC address, src/dst IP address). For example, any interesting packets will be passed from one pipeline to the next from IPPS to PPP. Any uninteresting packets are ignored. Future work might allow user level to tell kernel to ignore the flow.

## Components <a name="Components"></a>
![](https://github.com/tomsumardi/madeline/blob/master/design/diagrams/ipps/ipps_fig2.png)

                                  Figure 2 (component stack)

- Background configuration/registration thread
- RXTXAL RX and TX line configuration
- RXTXAL packet L2-L3 processing and filtering
- Logging

## Component descriptions: <a name="Componentdescriptions"></a>

### 1.	Background configuration/registration thread 
Background thread that is responsible for configuring and registering IPPS daemon, which uses AMQP as communication channel to the MS. 
Responsibilities:
- The only thread that is up and running when the daemon first started 
- Pfring configuration
- Spawning multiple worker threads based on configuration given
- Configures L2/L3 Filters
- Idle once configuration and registration have been successfully applied

#### state machine:
		|----------------|			|-----------|
                down -> up -> registering -> registered -> loading -> loaded 
 		|							|			
						error

Below is the bi-directional communication between MS and IPPS: 

#### IPPS -> MS registration:
- PPP uuid
- status (state-machine): registering, registered, error

#### MS -> IPPS registration:
- status (state-machine): registering, registered, error

#### MS -> IPPS configuration:
- pfring
    - Monitoring network interface(s)
    - Libpcap ruleset
    - Packet hash flow
    - ??
- L2-L3 rulesets

#### PHS -> MS configuration:
- status (state-machine): loading, loaded, error

### 2. RXTXAL RX and TX line configuration
Performs kernel level configurations such mmap, interface, pcap filtering, ring buffers , stream flows, etc.

### 3. RXTXAL packet L2-L3 processing and filtering configuration 
Packet L2-L3 processing and filtering functionality (context) will exist within each load balancer (worker) thread. The idea is to pipeline incoming packets into a series of packet processing component and filters. As illustrated on figure 1, the packets are dissected and inspected from layer 2 up to layer 3.
The filters will decide whether packets will be:
-	dropped, 
-	moved to Packet Payload Processing (PPP) component

![](https://github.com/tomsumardi/madeline/blob/master/design/diagrams/ipps/ipps_fig3.png)

                                  Figure 3 (state machine)

above explanation can be summarized with figure 3 diagram of state machine.
### 5. Logging
TBD
##Communication handshakes: <a name="Communicationhandshakes"></a>
Ladder Diagram: TODO
- Daemon to Management Server (MS)

        -> POST http://localhost:9494/api/v1/1/endpoint/register 
        '{"arguments": 
           {
            "component": "ipps", "guid":"392846198346912"
           } 
        }'
        <-- OK {"sts":"success", "message":"success"}, {"sts": "error", "message":"resource unavailable"}
    
        -> POST http://localhost:9494/api/v1/1/endpoint/configure
        '{"arguments": 
           {
            "component": "ipps", "guid":"392846198346912", "config":"{    }"
           },
           "config":"{    }"
        }'
        <-- OK {"sts":"success", "message":"success"}, {"sts": "error", "message":"resource unavailable"}
    
- Management Server (MS) to Daemon
    
        -> POST http://localhost:9494/api/v1/1/endpoint/alive
        '{"arguments": 
           {
            "component": "ms", "guid":"56e56546646454"
           } 
        }'
        <-- OK {"sts":"success"}, {"sts": "error", "message":"resource unaivaiable"}

