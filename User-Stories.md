Content Delivery Network

As a Content Delivery Network, we would like:
1.	To be able to receive common media containers for all LIVE and VOD content being submitted to our network for distribution. Having a single media container for a given asset:
a.	increases the cache efficiency (since only one copy must compete for space at the edge and mid-tiers) which in turn increases delivery quality-of-service.
b.	simplifies workflow actions such as file inspection, concatenation, encryption and modification.
c.	minimizes origin storage requirements
d.	minimizes midgress traffic
e.	removes the requirement for dynamic packaging services, thereby simplifying delivery workflow and raising network capacity. 
2.	For these containers to have consistent file extensions that predict their internal content – for example, audio, video, captions, timed text data, init segments. This allows delivery behaviors and caching rules to be assigned to media objects without having to parse their internal content.
3.	For these containers to have consistent mime-types that map unambiguously to their file extensions. This allows an edge server to set the appropriate mime-type in the response purely by inspecting the file extension of the object being delivered.
4.	For these common containers to carry easily parseable identifiers that describe and constrain their internal content, in the event that we need to manipulate or modify that content.
5.	For these common media containers to allow multiple DRM solutions to be used concurrently to protect the encapsulated media content, reducing the storage and caching footprint for encrypted content.

Content Distributor

As a Content Distributor, we would like:
1.	To be able to produce common media containers that fully contain and temporally align the video, audio, text, and images associated with a content presentation to simplify and consolidate the implementation of a rich presentation experience on device.
2.	To be able to produce common media containers that enable seamless adaptive switching of video and audio streams on a device in response to changes in the device runtime environment.
3.	To be able to produce common media containers with well-defined structures that can be directly addressed with multiple manifest formats to enable optimization of delivery infrastructure.
4.	To be able to produce common media containers with well-defined structures that enable splicing and combination of presentations via a manifest to enable ad insertion and alternate content replacement without needing to reprocess content.
5.	To be able to encrypt common media containers with industry-standard secure encryption methods in a way that is interoperable with multiple DRM solutions to reduce the processing load, storage volume, and CDN cache size of encrypted content.
6.	For these common media containers to define constraint profiles that enable simple detection of player compatibility across a wide ecosystem of players and devices.


CMAF User Story – Encoder / Packager
1. To be able to produce a common media container at various audio / video bitrates that will be playback various type of devices.
1. To be able to produce a common media container enabling low latency delivery on various device playback reaching the quality of broadcast, backward compatible with standard playback.
1. To be able to produce a common media container enabling fast channel start and fast channel change.
1. To be able to produce common media containers with well-defined structures that can be directly addressed with multiple manifest formats to enable optimization of delivery infrastructure.
1. To be able to produce common media containers with well-defined structures that enable splicing, ad insertion and alternate content replacement without needing to reprocess content.
1. To be able to produce a common media container enabling content protection.