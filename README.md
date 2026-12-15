### My science fair
## Overall idea
  This has a system where a key with an NFC tag baked in or stuck on it will be inserted into the lock, where an NFC reader will detect it. First, a handshake will happen between the tag and arwdiono. When the data is extracted from the tag, it will hash the tag to check if it matches its internal password. If so, then it will unlock the door. If not, the door will stay locked.
The unpickable lock
AI has been used strictly for research, not coding or ideas.
# 12/11/26
	I know exactly what I am going to make: an unpickable lock. This solves a real-world problem of pickable locks, such as the pin tumbler, which is the most common lock. I will put all design iterations on this Canva slideshow: https://canva.link/2v5qcpz9xsr3adu. This has a system where a key with an NFC tag baked in or stuck on a key will be inserted into the lock, where an NFC reader will detect it. When the data is extracted from the tag, the Arduino will check if the NFC is locked; if it isn't, it will deny it instantly; if it is, then it will hash the tag to check if it matches its internal password. If so, then it will unlock the door. If not, the door will stay locked. Stuff to still figure out
  How to say if the door is locked or unlocked without compromising the electronics.
  How to code this.
  Lockout mode after 10 failed attempts
Update: Found how to code this; software called PictoBlox.
Update: An external screen could receive only; the ardwion could be sent only. It could send to the screen locked or unlocked, and since it is one-way, the Arduino could not be hacked via radio signals.
Idea: I could use my Flipper 0, my phone, and my ardwio uno. All I would need left is an NFC reader.
# 12/15/26
	I have had a new idea on how to carry this out. Completely removing the Arduino. I would code the Flipper Zero to only allow the correct NFC tag in by displaying something on the screen and emulating an NFC on my S24+. Wait, no, I will still use the NFC and Arduino; it is easier to demonstrate than explain computer logic. Gotta update the Canva design.
	Ok, so, I need to have 2 specific NFC tags, which I will get, the NFC reader, and that's it. I will, uhh, wait to get it. And I have made a backup plan: how do different materials affect infrared signals, in case this doesn't work

