##Useful links:
* https://theimsjungle.wordpress.com/tag/s-cscf/
* http://telestax.wpengine.netdna-cdn.com/wp-content/uploads/2013/12/ClearWater-RestComm-Integration-2013.pdf

##Glossary
###IMS - IP Multimedia Sybsystem
IP Multimedia Subsystem or IP Multimedia Core Network Subsystem (IMS) is an architectural framework for delivering IP multimedia services. Historically, mobile phones have provided voice call services over a switched-circuit-style network, rather than strictly over an IP packet-switched network. Alternative methods of delivering voice or other multimedia services over IP have become available on smartphones (e.g. VoIP or Skype), but they have not become standardized across the industry. IMS is an architectural framework to provide such standardization.

###TAS
Telephony Application Server

###B2BUA
Back-to-back user agent (B2BUA) is a logical network element in Session Initiation Protocol (SIP) applications.[1] SIP is a signaling protocol to manage multimedia Voice over Internet Protocol (VoIP) telephone calls. A back-to-back user agent operates between both end points of a phone call or communications session and divides the communication channel into two call legs and mediates all SIP signaling between both ends of the call, from call establishment to termination. As all control messages for each call flow through the B2BUA, a service provider may implement value-added features available during the call.

###HSS
Home Subscriber Server, plays role of a location server. Also server as a single point of provisioning of IMS subscribers and their services. Also acts as AAA server.

###AAA
Authorization, Authentication and Accounting protocol.

###CSCF
Call Session Control Function (CSCF). The Call session control function plays an important role in IMS. The CSCF node facilitates SIP session setup and teardown.
The Call Session Control Function is divided into three logical verticals:
* Proxy CSCF (P-CSCF)
* Interrogating CSCF (I-CSCF)
* Serving CSCF (S-CSCF)

####P-CSCF
Acts as the entry point in the IMS core network. All UE’s (User Equipment) in the IMS are attached to the Proxy CSCF. The P-CSCF may be in the home domain or in the visited domain. The P-CSCF is responsible for routing incoming SIP messages to the IMS registrar server and for facilitating policy control over the Rx interface towards the PCRF (Policy and Charging Rules Function). The P-CSCF is also responsible for setting up IPSec Security associations with the UEs, thus ensuring secure access to the IMS core.

####I-CSCF
Acts as an inbound SIP proxy server in the IMS. During IMS registrations, the I-CSCF queries the HSS to select the appropriate S-CSCF which can serve the UE. During IMS sessions, the I-CSCF acts as the entry point to terminating session requests. The I-CSCF routes the incoming session requests to the S-CSCF of the called party. The role of the I-CSCF in the IMS core network is minimal. However, its property of S-CSCF selection can be utilized for load sharing amongst multiple S-CSCF nodes in the IMS core.

####S-CSCF
S-CSCF is the heart of the IMS core network. The S-CSCF acts as a registrar server, and in some cases as a redirect server. It is the central point for IMS service control over the ISC reference point. Moreover, the S-CSCF facilitates the routing path for mobile originated or mobile terminated session requests. The S-CSCF is the most processing intensive node of the IMS core network due to its initial filter criteria processing logic which enables IMS service control. It also interacts with the Media Resource Function over the Mr interface for playing tones and announcements.
