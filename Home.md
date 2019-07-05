Welcome to the homie_heatPump wiki!

For starters, thought I'd show some pics. of my setup and use of the ESP8266 with the heat pump.  By way of explanation, yes this _was_ a mini-split unit (1.5Ton) but, right from delivery, I'd cannibalised the interior unit and the external compressor and condenser are now hooked up to an A-Coil in my furnace for central air!

Why?  Well, I get much higher efficiency unit this way without the cost.  Also, I like the TXVs being electronic and outside rather than in the furnace and they are way more efficient and maintenance free than mechanical ones. I don't expect many people to do this but still, this project is likely useful for others.

How does it work without the interior fan motor?  Used a good'ol 555 timer circuit to fool the heat pump controller into thinking that the fan was there.  The air handler/furnace has RS485 standard communication and there is need to get internal fan speed to the air handler.  Thus, this project is borne.  To link this common unit to N.American 'standard' (It is called something different by every brand and the open alliance page went dark a few years ago.  Thus, the culture is defined, need I say more.). 

Remote and display board that are being replaced by this project : ![Display board and remote](https://user-images.githubusercontent.com/25204173/51087601-60fd0680-1723-11e9-8a81-807f99f067e9.JPG)

Location of new A-type evaporator coil (a 2Ton aluminium Goodman one with the orfice removed -- VERY 
IMPORTANT as electronic TXV valves already perform this function in the compressor unit outside):
![](https://user-images.githubusercontent.com/25204173/51088046-2b5b1c00-1729-11e9-9a1b-ae3d24a8eab1.png)

Test rig with NodeMCU V1.0 (ignore the other unconnected chip, it is for another project), a level converter project board, and an 8-pin connection header :
![](https://user-images.githubusercontent.com/25204173/51088164-788bbd80-172a-11e9-9202-82319f1a1cdc.JPG)

Final device after testing:
![31EC0581-7CD4-447D-AD46-97C4E6919211](https://user-images.githubusercontent.com/25204173/60711390-d67fad80-9ee2-11e9-9bcf-66bbce71e6b8.jpeg)
![74EC6DDD-B5FB-4ED1-8D96-844A9F6C5BE6](https://user-images.githubusercontent.com/25204173/60711391-d67fad80-9ee2-11e9-984e-2b4ea346b3e5.jpeg)
