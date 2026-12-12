
# 8th October, 2026: Mouse Prototype
I decided to start with a prototype to first get the sensor working and counter any problems before i move on to the main board…..so i created a schematics and pcb for the sensor arcording to the sensor datasheet and i also added some silkscreen to the board and countered all errors by the drc

https://lapse.hackclub.com/timelapse/YLul_ks-dd0N

![Screenshot 2026-10-08 171843](https://halflife.hackclub-assets.com/hackclub-half-life/sessions/vN9PxyQSUBhHT6mnBWDiwdD632NQBv8i/a52d1f813ef60c6ffb8f199d8f2bf4149125965072e2e867cc489810ef483e05.png)
![Screenshot 2026-10-08 171911](https://halflife.hackclub-assets.com/hackclub-half-life/sessions/vN9PxyQSUBhHT6mnBWDiwdD632NQBv8i/41f52297dc9de00248d347b7469343921ede516b393a11e4db5de8a40cce34c2.png)
![Screenshot 2026-10-08 172110](https://halflife.hackclub-assets.com/hackclub-half-life/sessions/vN9PxyQSUBhHT6mnBWDiwdD632NQBv8i/724a00276aadfc59da76713c8fe45742c2bb9b2d83ccbc1962aee0b96fd5e989.png)


**Total time Spent: 3h 22m**


# 9th October, 2026: Mouse Schematics
So i decided to scrap the idea of making a prototype first and just decided to commit to everything....so since this is a vertical mouse, designing everything in one pcb would not be possible so as of now(SUBJECT TO CHANGE!) there will be 3 boards....the main board, which would be in the base and hold the sensor and mcu and also some leds...then we have the button borad, which would hold all the buttons and the scroll wheel encoder and aslo some leds....and maybe an extra board just for leds (cant have too many RBGs) so thats the basic idea for now
Anyways for todays work what i did was to design the schematics for the main board....that is the sensor, mcu and led connections and also capacitor filters (or decoupling [or sum i think]).....oh have i stated that ill be using a rp2040 zero as the mcu and qmk for the firmware so i can sync it with my keyboard....so i guess thats it (for now!!!!!)

https://lapse.hackclub.com/timelapse/C3neIFGBjctD

![Screenshot 2026-10-09 002607](https://halflife.hackclub-assets.com/hackclub-half-life/sessions/vN9PxyQSUBhHT6mnBWDiwdD632NQBv8i/2c951849b3e54d9936813d2bbb2421f8bb8f11166f6fcf54a19d70368bc63ceb.png)
![Screenshot 2026-10-09 002358](https://halflife.hackclub-assets.com/hackclub-half-life/sessions/vN9PxyQSUBhHT6mnBWDiwdD632NQBv8i/092e72a8e41006b66402682ae10b0f7ce1b951063e7267c2acb8fcae7a11cdfd.png)
![Screenshot 2026-10-09 002427](https://halflife.hackclub-assets.com/hackclub-half-life/sessions/vN9PxyQSUBhHT6mnBWDiwdD632NQBv8i/c6ba4e42e4428f9b4f27622f1b7790289a3ca8998bcfcdc8212f45bcc57b7dc7.png)
![Screenshot 2026-10-09 002445](https://halflife.hackclub-assets.com/hackclub-half-life/sessions/vN9PxyQSUBhHT6mnBWDiwdD632NQBv8i/38407988b77045082f815353c36dda7ee30ba724eae64b9c55136ff9dd427526.png)
![Screenshot 2026-10-09 002505](https://halflife.hackclub-assets.com/hackclub-half-life/sessions/vN9PxyQSUBhHT6mnBWDiwdD632NQBv8i/4ef6879e5d4f0f05157137eeb9b07ff950193c9499d4158b52db1b48735d3615.png)

**Total Time Spent: 1h 17m**


# 10th October, 2026: Mouse Schematics 2
So today i think ive finnally completed the full schematics for the mouse….i added the button pcb today with a single sk6812 mini e, the rotary encoder and all 8 buttoons…. i had problems finding a mouse rotary encoder footprint so i watched a footprint guide and made my own and then i researched connectors (cuz i obv have to connect the two boards one way or the other) and i went with the jst zh connectors….i think thats all….i wired the buttons arccording to the mouse sensor data sheet and i added all the labels and connected it to the controller (ive almost run out of Easily usable gpio pins) …..im supposed to start the pcb but it already late anyways it gives me time to think about extra features and errors in the design

https://lapse.hackclub.com/timelapse/nKsvm_1ENQPn

![Screenshot 2026-10-10 223042](https://halflife.hackclub-assets.com/hackclub-half-life/sessions/vN9PxyQSUBhHT6mnBWDiwdD632NQBv8i/6338fb4b6fbab433be6f9bafb7845329729646e03e6e4ab921f2f8d60219d7ab.png)
![Screenshot 2026-10-10 223054](https://halflife.hackclub-assets.com/hackclub-half-life/sessions/vN9PxyQSUBhHT6mnBWDiwdD632NQBv8i/2fe7d7a27c36c600971e2e0544e5a03fab0d2d05ca7e1584cf1882986266cb88.png)
![Screenshot 2026-10-10 223340](https://halflife.hackclub-assets.com/hackclub-half-life/sessions/vN9PxyQSUBhHT6mnBWDiwdD632NQBv8i/da96ec4818439d2fc0c7a78a894edfd685ec76ed5a19a788d6db411c98fe41c7.png)
![Screenshot 2026-10-10 223354](https://halflife.hackclub-assets.com/hackclub-half-life/sessions/vN9PxyQSUBhHT6mnBWDiwdD632NQBv8i/72b5f16a92db95bf1bc34741864cf132158223bcbfa2d999c5af2d1e0a342630.png)
![Screenshot 2026-10-10 223406](https://halflife.hackclub-assets.com/hackclub-half-life/sessions/vN9PxyQSUBhHT6mnBWDiwdD632NQBv8i/12590eb8f5a12e5368412ffa47a7730e84ccfb22e66d493beaf00c81af50c94d.png)
![Screenshot 2026-10-10 223430](https://halflife.hackclub-assets.com/hackclub-half-life/sessions/vN9PxyQSUBhHT6mnBWDiwdD632NQBv8i/fc252ff924dceecc4cee76f73c43b6d86297b16517094b5c76d7e53eaa0538ca.png)

**Total Time Spent: 3h 35m**

# 11th October, 2026: Button Board Pcb Design
i did the pcb design for the button board today, i laid out all the compoments and routed them to the jst connectors and the rest, the power lines gets a seperate jst connector....since i was routing all the components to a jast connector...everythiing around the jst was kinda cramped and routing proved to be difficult but i got it done eventually

https://lapse.hackclub.com/timelapse/jFKMXE5_Gvbo

![](./Images/Button-Board/Full-pcb-design.png)
![](./Images/Button-Board/3d-pcb-front.png)
![](./Images/Button-Board/3d-pcb-back.png)

**Total time Spent: 2h 43m**

# 15th October, 2026: Finished the main board PCB design
i finished the main mouse board pcb today….this board will hold the MCU and the mouse sensor (plus ALOT of Cap and Res)….i made sure to connect the jst pins very well cuz that is what is going to connect the two board together …i guess now its to move to the CAD 

https://lapse.hackclub.com/timelapse/zXjJy9GyL1mH

![](/Images/Main-Board/pcb-design.png)
![](/Images/Main-Board/pcb-front.png)
![](/Images/Main-Board/pcb-back.png)

**Total Time Spent: 2h 15m**

# 24th October, 2026: started the CAD
So today i started with the CAD... and trust me i had absolutely no idea what i was doing...i tried to create a stand for the two boards to rest in inside the case....i was having trouble joining the two of them together...it wasnt going as planned and i didnt see a way foward after that...so i lowk went to search for some tutorials

https://lapse.hackclub.com/timelapse/LaPKxfqORLe1

![](/Images/CAD/huh.png)

**Total Time Spent: 1h 28m**

# 26th October, 2026
Finnally, After who knows how long (we all do), ive gotten the shape of the mouse ofcourse there is still a lot more tweaks and stuff to add but that wont be an issue anymore now that ive gotten the shape right (i hope)

https://lapse.hackclub.com/timelapse/fgXoCCs0VSGI

![](/Images/CAD/basic-shape1.png)
![](/Images/CAD/basic-shape2.png)

**Total Time Spent: 7h 22m**

# 30th October, 2026
yhh im just tryna tweak it more to make it feel more smooth and ergonomic...and i tried too hollow it out but my fusion kept crashing again and again....ill have to think about how ill go through with this....

https://lapse.hackclub.com/timelapse/Vp0ktQxw9aQK

![](/Images/CAD/CAD02.png)

**Total Time Spent: 2h 16m**

# 2nd November, 2026
yh i finnally hollowed it out and gave it a thickness....im not sure that this design will feel good so ill try to print a prototype first and get the feel and make changes 

https://lapse.hackclub.com/timelapse/N8NL-ZU-2BhG

![](/Images/CAD/hollowed-cad.png)

**Total Time Spent: 37m**

# 12th December, 2026
Its been long i journaled on this project....it was on a pause becuase of my keyboard build....so today i just cutout the holes for the sensor on the cad and made a mmount for the main PCB and cutout the spaces for button and scroll wheel 

https://lapse.hackclub.com/timelapse/Ptoodqhxz6Er

![](/Images/CAD/CAD004.png)
![](/Images/CAD/CAD003.png)

**Total Time Spent: 2h 20m**
