# TCP (Transmission Control Protocol)

## Summary
TCP/IP is a pairing that you will find all of the place. TCP controls the reliability of data transmission and IP handles the addressing and forwarding of data transmission. These are part of a protocol stack. An example stack is HTTP - TCP - IP - WiFi; where HTTP is used to get the web page html, TCP controls the transmission, IP controls that addressing (internet), and WiFi controls the transmission on the local network.

A reliable data transmission meets the following requirements:
- All the packets reach the destination, that is no packet is lost. You don't want letters or sentences missing when you send your email or instant messages.
- There is no such delay that would affect data quality. You want your conversation during your VoIP call or streaming audio to be consistent, failing which the spoken words would be unrecognizable. 
- All data packets are reassembled in order. You want your words in a sentence of your email to be in the order you wrote them. Else, the deer may eat the lion instead of the more natural converse.

TCP works by creating and maintaining a connection that transmits data, while having received packets send an acknowledgement. If an acknowledgement isn't received before the time-out the missing/delayed packets are resent. Packets can also not be received out of order, and will result in no acknowledgement being sent - therefore they are resent in order. Due to the way that TCP handles errors and re-transmits it can result in latency.

The TCP and IP standards are defined by the IETF (Internet Engineering Task Force).

### Resources:
- [TCP - Explained](https://www.lifewire.com/tcp-transmission-control-protocol-3426736)
- [TCP Code Examples](https://techbrij.com/node-js-tcp-server-client-promisify)
- [What is TCP?](https://searchnetworking.techtarget.com/definition/TCP)