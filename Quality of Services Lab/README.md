**QoS Lab**

Project Description: Configure Quality of Service (QoS) to prioritize important network traffic and manage bandwidth during congestion.

**Example Traffic Classification**
Traffic	Priority
Voice	High
Video	Medium
Normal Data	Standard

**Cisco Router QoS Configuration**
This example classifies voice traffic using DSCP EF and gives it priority treatment on the WAN interface.

enable
configure terminal

class-map match-any VOICE
 match ip dscp ef

policy-map QOS-POLICY
 class VOICE
  priority 256
 class class-default
  fair-queue

interface g0/1
 service-policy output QOS-POLICY

end
write memory


The 256 value is the configured voice priority bandwidth in kbps. Ensure the interface and IOS image support the selected QoS features.

**Verification**
show policy-map
show policy-map interface g0/1
show class-map
show running-config

Expected Result: Voice traffic marked with DSCP EF receives priority treatment over ordinary traffic during congestion.
