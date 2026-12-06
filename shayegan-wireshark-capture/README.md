# Wireshark capture on the Asterisk server

*By Mahdi Shayegan*

I ran Wireshark right on the Linux VM where Asterisk is running and recorded a call from my PC (ext. 101) to my phone (ext. 102). Since every call goes through the server, I could see both sides of the call in one capture.

## 1. End of the call

![End of the call](images/shayegan-01-call-ending.jpg)

This is the end of the call. You can see the last voice packets, the hang-up on both sides, and the small keep-alive packets the phones keep sending to stay connected.

## 2. SIP messages only

![SIP messages](images/shayegan-02-sip-messages.jpg)

My first call failed with a 404 because my phone wasn't registered at that moment. It registered about 15 seconds later, and the second call went through fine.

## 3. Inside one INVITE packet

![INVITE packet](images/shayegan-03-invite-packet.jpg)

I opened one call request to see what the softphone was asking for: audio on port 4004 using G.711.

## 4. Calls Wireshark found

![VoIP calls](images/shayegan-04-voip-calls.jpg)

The working call shows up as two parts, because Asterisk sits in the middle and makes its own call out to my phone.

## 5. The whole call, start to finish

![Call flow](images/shayegan-05-call-flow.jpg)

The full call between my PC, the Asterisk server, and my phone, from the first ring to the hang-up.

## 6. Voice streams

![RTP streams](images/shayegan-06-rtp-streams.jpg)

Four voice streams, one each way on each side of the call, and not a single packet lost. The same stream IDs show up on both sides, so Asterisk just passed the audio through without changing it.

## 7. Packet by packet

![RTP analysis](images/shayegan-07-rtp-analysis.jpg)

Going through the voice packets one by one. Nothing was lost, but some packets came in pairs instead of one every 20 ms.

## 8. Timing graph

![RTP graph](images/shayegan-08-rtp-graph.jpg)

The flat line at 20 ms is normal timing, and the thick blocks are where packets arrived in pairs. My guess is it's my PC being busy running the VM, not the network, and the call still sounded clean.
