#### 01/08/18 <br>

Looked into ESC Boards

There are two varieties of Electronic Speed Control (ESC) boards on the CX-20 drone we have.  Three are labeled MFL1218 V1.6, and one is labeled XGW_ESC V2.4b.  The MFL boards have a white and black wire connected to the controller boards, while the XGW also has a red wire connected. <br>

I've done what I think is a thorough search of the internet, and I can't seem to find any sort of official documentation for these boards, but there is still a good amount of information available on drone hobbyist forums. <br>

The XGW board seems to just be a newer version of the MFL boards.  The third wire is a 5V line from the battery elimination circuit on the XGW board, to supply the controller board, explaining why only one of the ESCs has this wire attached, though they all have BECs. <br>

There might be some slight differences in how the ESCs respond, as they may have different firmware (I'm not 100% sure on this point).  The older boards don't seem to be able to be loaded with different firmware, but the newer one should.  [BLHeli](https://github.com/bitdump/BLHeli) should be able to be loaded on to the XGW board, and allows you to tweak its settings.  This should allow us to make up for any differences in the two boards.

