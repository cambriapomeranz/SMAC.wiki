#SMAC 5.0 Blocks Assembly: 

##Components Overview: 
The cubes are made of the following components: 
+ **3D printed chassis parts**: A Lid and Core component comprise the hypercube, see the STLs and SolidWorks files. Both parts need to be configured with a lot of heat-set thread inserts for [M3](LINK) and [M2](LINK) screws. See assembly section for more details.  
+ **Laser-cut face parts**: Each side has a laser-cut face for the Inchworm’s end-effector, or EE, to hook onto. The screw holes on the faces need to be manually chamfered after cutting. See assembly section for more details. 
+ **Magnet arrangement**: Each face of the cube has a magnet pattern that is radially symmetric, so that any face can attach to any other face of any other cube, regardless of orientation. Setting up the magnets correctly is **extremely tricky and easy to mess up**. Extracting the magnets usually means drilling a small hole from the backside and pushing the magnet out with a small Allen Key. The lids have these holes built in. See assembly section for correct installment of magnets.  
+ **Electronic-guts assembly**: The electronics consist of a Raspberry Pi centerboard PCB that connects to a faceboard PCBs for each of the six faces of the cube, and two LED units that light up two opposing sides of the cube for visual connection indication. 
##Assembly: 
Before doing any new assemblies, I would recommend disassembling an existing cube to understand how it was put together. It will make the explanations make a whole lot more sense, since it’s tricky to explain some of this. Note that all the screws are stainless steel to make them highly NON-magnetic. 
###Parts List:  
+ 1 Core & Lid chassis parts printed 
+ 6 freshly laser-cut faces (unchamfered) 
+ 8 [M2x4mm]([LINK](https://www.amazon.com/uxcell-M2x4mm-Thread-Socket-Screws/dp/B011BNU6TY/ref=sr_1_3?crid=2GI3E2141A3A4&dib=eyJ2IjoiMSJ9.WuU1LN6_z4EgRe2WetgSgc1c4h9f1PHL_Od4U89RDtwFxX31FjjoW-OQwCA0PbJqHNw_6VcVZRcpU9Ee4Wma0NEyb2f3p9dUMA0DUCak17yzCcf99B7WRGGjYY5H5xml5r9BTCBo9XxNDU5CHlV_J_0N-cN_T_WRJVjm7YbFvaNDVG-yzvjKsAR642UWK591nMfW6P2oBZrSCvacc1yOwP4kqh-hsMBXDIGJwnMcN2BB1Y_uxRZIJ_uAAHUhhAAw8SF71kJgaRpMvavKFh7t3XjoPgrVmZaRyL-GTug4mX4._-GoopgB9O36rJ3lxstisZ-0Kk8SDnO5GPqO_Av1K8A&dib_tag=se&keywords=UXCELL+M2x4mm+cap+head+screws+stainless+steel+100pcs&qid=1725981166&s=industrial&sprefix=uxcell+m2x4mm+cap+head+screws+stainless+steel+100pcs%2Cindustrial%2C86&sr=1-3)) cap head screws. 
+ 4 [M3x25mm]([LINK](https://www.amazon.com/METALLIXITY-Countersunk-Machine-M3x25mm-Stainless/dp/B09Y5QJDXB/ref=sr_1_2?crid=2G79QHMD04QMO&dib=eyJ2IjoiMSJ9.aJLQFAO4JBETLFFMBy3dLqfkuch38oOYgoHeHG0UokRUr3KYU4pwH8b69t8RJx5efkOnpAOzAgoKDDUFWRuFod71vU2tNoVIf-QecjlEQsbaI_cJAEX2Qnovs4wwsVvxlsSN3hmhjCxhlArxjTUL8ERyqwvHWLT8YQ2V86pXdPkSIO_wcCzo9q9HKPH2e0SXGKLoF7NBtG7YutvTAzkyOIpIk6P84uqG8ibDv1gOdyQ.e5pa-C5Rcj28mNVUFUs7j7MlyaGxjSKw4Tegplvf-pI&dib_tag=se&keywords=M3x25mm%2Bcountersunk%2Bscrews%2Bstainless%2Bhex&qid=1725996373&sprefix=m3x25mm%2Bcountersunk%2Bscrews%2Bstainless%2Bhex%2Caps%2C87&sr=8-2&th=1)) countersunk flat head screws. 
+ 20 [M3x6mm]([LINK](https://www.amazon.com/uxcell-M3x6mm-Machine-Stainless-Fasteners/dp/B07WCT7SX7/ref=sr_1_5?crid=20G29IIKMTTY9&dib=eyJ2IjoiMSJ9.dgc6XLXszQdoY-1VuzLjJLXi7SvHC0q0zhjhH89vwlD8GTIgw52SlUNCGHhYmp8Mol8qcWrCE1EBm4kCMEEpyhb9JOAPX0-BES0XhM4bOYiI7RWKQcRNcK69ZzcOF9Xrp_GdmfqE2rXzAcs-O-125T2m2s63oszec_Ql3g2un7kpbl5uZ2Zurv75jfJwYbfPIM07qwlrCYTsaZDJLM88ude54IE7QnVGeN49c6cm0VU.weQ8h-UPy13OzQEnR7x4Uxk0ArNrFgQbfpU_u5TkdCI&dib_tag=se&keywords=M3x6mm%2Bcountersunk%2Bscrews%2Bstainless%2Bhex&qid=1725996309&sprefix=m3x6mm%2Bcountersunk%2Bscrews%2Bstainless%2Bhex%2Caps%2C73&sr=8-5&th=1)) countersunk flat head screws. 
+ 8-10 [M2]([LINK](https://www.amazon.com/AIEX-Printing-Embedment-Automotive-M2x3x3-5mm/dp/B0B8GN63S2/ref=sr_1_3?crid=8SQCTOUDOIUU&dib=eyJ2IjoiMSJ9.ZDpbfYxlysnjXiPNyegGiB59WWT-DvG0_UDJ0gu92-OG1mynow6xrRDL6Aq8x9IDy9Xxdz46PsVIdvBaTvqXfdMXNsEaiosvc141JPEyyokQHPE3F028wn-LmEY9OUmc-rgSDv51ms7TtwTG75__fk4Thb5Iu7S4z7bE6NzDS50nQw7NGYuUWR7Yx1wBKktZDVhknSzlBGsxJ39JI9jd4KJzhtnoA2E_AbI_xARtz6M.KjuoffL0nBfsOqCc7Zn9md9qmoQR4FdwSlWok2nIdCU&dib_tag=se&keywords=m2+insert+AIEX&qid=1725979627&sprefix=m2+insert%2Caps%2C156&sr=8-3)) heat-set thread inserts. 
+ 4 [M3 long]([LINK](https://www.amazon.com/ruthex-M3-Threaded-Inserts-RX-M3x5-7/dp/B08BCRZZS3/ref=asc_df_B08BCRZZS3/?tag=hyprod-20&linkCode=df0&hvadid=693675076797&hvpos=&hvnetw=g&hvrand=396102289531945825&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9001843&hvtargid=pla-925706318765&psc=1&mcid=f88b0af94cba33daa4d3156543ab3813)) heat-set thread inserts. 
+ 10-20 [M3 short]([LINK](https://www.amazon.com/uxcell-Knurled-Insert-Female-Embedding/dp/B09MCWTBCC/ref=sr_1_4?crid=3NMLLLUDE7PYG&dib=eyJ2IjoiMSJ9.dwCl8Z8C8_nv6lvu3W4OvWlMjEZXp4qpGBzaLE1iXZ5MrHVYfZ_34KYSye1iBCCx4HE3X7yz1hIrvXjglRcJqVq10-xPI2suY9zTPE3M5FhKSLnQ-b3hwcH5aKUwXXx1czQaQb_B2m41uIcA1Q4g3LjRHjJ0B_omZOc0AMK6KlSS_MWKT-9eMT5XyCCgLWo0-bq2RZ1E87bQy8_L621Xs7o4-iOmCXETGGpxbm-DvOY.CzzFvJdwelwIrsLNZTF7p1FMs6E_CYmubbMxvEJRk54&dib_tag=se&keywords=M3%2Bthread%2Binsert%2B4mm&qid=1725981859&sprefix=m3%2Bthread%2Binsert%2B4mm%2Caps%2C94&sr=8-4&th=1)) heat-set thread inserts. 
+ 2 RGB LEDs soldered to appropriate connectors. 
+ 6 faceboard PCBs soldered to appropriate connectors. 
+ 1 Rasperry Pi centerboard PCB with connectors, RPi, and resistors soldered on. Match the orientation and location of the soldered parts to existing cubes. 
+ 1 battery, NOTE: once connected the cube is ON. 

###Tools List: 
+ Soldering iron or heat-set thread insert pressing rig. 
+ Set of Metric Allen keys or screwdrivers, such as an IFIXIT kit. 
+ Vise for pressing in magnets. MQP lab should still have one. 
+ Chamfering bit and compatible drill. 

###Assembly Process: 
####Thread Inserts: 
+ Start with setting in the thread inserts onto the 3D printed parts. Set the iron to start getting toasty. Regarding the prints, our team used a Bambu lab printer to increase print speed reduce support material. Models are designed to reduce support material need regardless. Okay, by now the iron’s probably hot enough to move on. 
+ Press in **short** M3 inserts to at least two diagonally opposing corners of every face of the cube. They are designed for having 4, but tests showed it was not necessary. You can always practice pressing them in on a dummy print. The corners can especially get goopy since there’s less material around the insert. 
+ Press in four **long** M3 inserts onto the top of the cube Core print. Four should be used to ensure a tight light-blocking seal between the Lid and the Core. 
+ Press in the M2 inserts onto every face, including the lid’s face. They go in the center square space that will accept the faceboard PCB later. A total of six should be used here. These inserts are tiny and can easily fall off the iron. If they go in slightly diagonal, it is usually fine. 
+ Press in two-four M2 inserts into the inside of the Core print. There are tiny spots on the inside which will be used to mount the centerboard PCB. In our tests, two were plenty sufficient. 

####Magnet Arrangement: 
+ Start with a Lid print. The newer prints of these have holes on the backside to push out magnets if pressed in incorrectly.  
+ Pattern Explanation: Essentially, there are four sets of two magnets pairs spots on every face. Use previous cubes to orient which pole should be in each side of the pair. You’ll notice a lot the faces have 6 magnets, not a complete 8. This is to control the effective strength of the cube-cube connection, we talk about this more in the paper. Cubes that have more magnets were either done by mistake, or during testing stronger configurations. See the picture below to understand the radial pole pattern. Without a compass, we don’t know which color is North versus South, but all that matters is all the blues are one pole and red the other, and that they match other cube faces, not mirror. See the diagram below:
![image](https://github.com/user-attachments/assets/b3cf9f6f-ea2b-430c-89f5-c2f184c9de0f) 
+ When putting in the magnets, start by placing a magnet on an existing filled face on a cube. Let this orient yourself with what side of the magnet is what pole. 
+ To place the magnet, a great method we found was to attach the outside-facing side of the magnet to a vise jaw, and then clamp it into the cube’s correct slot. The vise keeps all the magnets flush with the cube face. In the image below you can see the last bit of the magnet being pressed into the upper slot of the side of a cube Core print. We’ve put tape on one side of the jaw to protect the cube from marring, since that side of the jaw could not be flipped to the flat side.
![image](https://github.com/user-attachments/assets/70956149-a832-4145-b658-fc50c66091b5)
####Putting in Electronic-Guts: 
+ At this point, the cube, block, hypercube whatever you want to call it, will have thread inserts and magnets pressed into the 3D prints. At this stage it is ready to accept electronics. 
+ Place the battery into the bottom of the cube Core. Leave it disconnected from the centerboard at this point. 
+ Feed a faceboard PCB to the bottom-side cavity in the Core print, with the connection cable attached. This will be the bottom-facing faceboard. Faster faceboards with the M2x4mm screws. 
+ Do the same for each side of the cube Core, and one for the cube Lid print. Set the lid with it is cable and faceboard aside until final assembly. 
+ Place the LED units in by pressing the LED bulb in from the backside until it is fully in its slot. This can be hard to do by hand. I recommend getting it started by hand, then using a thin Allen Key to push it the rest of the way. 
+ Now it is time to lower the centerboard into the cube. Attach each of the faceboard PCB cables to their respective slot on the centerboard. All the ports are labelled J1-J6 on the centerboard PCB itself. Match the configuration from previous cube for organization and standardization. Code-wise it should not matter, however leave the top-facing connector for the Lid’s PCB. 
+ If you wish to have the cube ON, connect the battery at this stage. After choosing to attach the battery or not, screw in the centerboard to the M2 thread inserts we pressed in earlier. 
####Faces: 
+ Faces are done last because by attaching them to the cube, you screw the Lid and Core together. 
+ Each laser-cut face needs to be chamfered which is easier and quicker than it may seem. Using a chamfering bit, like seen below, slowly carve a chamfer on each hole on a face. Of course, make sure the chamfers are all on the same side of the part.  
+ NOTE: As for chamfer depth, you want a screwhead to lie flush when seated in the hole. Go back and forth between testing the screw and the hole depth until you get a feel for it. 
+ NOTE: As for chamfering speed, don’t go too fast or the bit will kind of bounce inside the hole and carve more of a hexagonal shape. If you inspect some of the parts we made, you might catch that a few times. I suggest practicing on any scrap part with a hole in it like seen below:
![image](https://github.com/user-attachments/assets/8f0e68a2-75cb-4fd0-a2b8-3e5bcf0a3f51)
+ Now all the faces are chamfered, and you are ready for final assembly. 
+ Join the Lid and Core together. Place one of the faces onto the top, before using four of the M3x25mm screws to fasten the lid to the core. This step will be very tedious, as getting the faceboard cables to all fit is hard. If you need to, unscrew a faceboard and poke around behind it with an Allen Key to move the cables around. 
+ Attach the remaining faces to the cube with the M3x8mm screws. 
+ A cube is now complete.  
