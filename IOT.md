You can indeed use this system to send messages from arduino to arduino.
Since the arduino has very little memory we use a stripped down version of the sendContainer / MessageData.

it looks like this - the length in bytes:
* options -1 (clues how the next bits should be interpreted)
* sender -16
* receiver - 16
* type - 1
* mlen - 2
* payload - 0 to 65000 
    - signature - 64 (optional)

usually the payload is also encrypted end to end so the payload internally looks like this
* crypto header - 20+ 16
* actual payload - length of real payload padded to next 4 bytes

All of this is encrypted with [libhydrogen](https://github.com/jedisct1/libhydrogen) since it is the only library smal enought to fit on the arduino.
If you have sufficient memory and cpu power please us the normal ssl webscoket since it is easier to use and develop with.

You might ask yourself why signature is optional and how this is determined. This as well is because the total header size with encryption header is already `72` bytes for end to end encrypted messages and additional 36 for a total of 108 bytes when sent encrypted to the server.
However this could already be too much for the arduino considering you also need an encryption key and state as well as the library and don't forget your own code.  
So how do disable/enable signature?  
You do it by setting the 8th bit of the `options` to 1/0

message options by byte backwards [87654321]:  
1. : signature yes/no



