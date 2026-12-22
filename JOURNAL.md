---
title: "Firefly"
github: "https://github.com/flash320f/fire_fly"
description: "I am attempting to design a STM32 devboard using STM32H743VIT6. This devboard will be powerful and hopefully be used as a FC in future projects."
created_at: "2026-11-24"
total_time: "42h 42m"
---

# December 2, 2026: Set the base for schematic - power pins, nrst, boot0 and GND
<!-- fabricate:entry 4308 -->

I started by choosing a template for STM32 MCU in Kicad 10.00.

![](https://fabricate.hackclub-assets.com/8a5b8ef43104a38900b10017d126d954183bf20161fa4141e59ff9e91d655f1b/image-png/Screenshot%202026-11-29%20230840.png)
This template gave me the pinout labeled and the PCB devboard outline. The MCU i chose is STM32H743vit6 and it is one hella powerful beast. Placed it in the schematic and started to wire the power pins first.

![](https://fabricate.hackclub-assets.com/5c7eefc93231b7633c5e3ba7196a0d4d9f0594b9762fffb223daa39a95ea0c67/image-png/Screenshot%202026-11-29%20230935.png)
![](https://fabricate.hackclub-assets.com/8d03f7cc05e510e7be3d7c68ad043097665c53fa152a9601d8cde5eeb5742345/image-png/Screenshot%202026-11-29%20232845.png)
By STM design rules, the power pins require 100n Farads decoupling capacitors (I got to know this from YT) so I placed the caps. To my knowledge the VDDA is for analog and needs a more refined power signal so some extra filtering is done for that by adding a ferrite bead which turns high freq signal into heat, effectively refining signal.

![](https://fabricate.hackclub-assets.com/9d7a7f17f8f40af435ad5159ad7a3ddacdfcc1ca76c1933260da9ebf1e7963ef/image-png/Screenshot%202026-12-02%20003627.png)
The ground pins on this MCU are VSS and VSSA which connect to GND. The VCAP pins also require 2.2u Farads caps for noise filtering as well

![](https://fabricate.hackclub-assets.com/627525b3a15265e4aff87c28939570bfd9b7997f9d27d8bca19348d39cdacaae/image-png/Screenshot%202026-12-02%20002031.png)
![](https://fabricate.hackclub-assets.com/651906edfb7f61721d1a0577a619f700f13b4035f9aa7b69c9f747b7eddac40e/image-png/Screenshot%202026-12-02%20004837.png)
The VREF+ pin needs to be tied to VDDA even though it is internally connected to VDDA. Typically through 100n farad cap.

![](https://fabricate.hackclub-assets.com/71d9e9ad5d9164cff3de9414e1964a3bec524a427c2dc3125eae99a6e4892433/image-png/Screenshot%202026-12-02%20005158.png)
Noew for the NRST pin, the stm framework tells that by default it is pulled high so that chip doesn't reset, to reset manually a push button is used to pull the pin low.

![](https://fabricate.hackclub-assets.com/28c9446c73257a491fdf5f44f35b32763050bf3884fa5565d5a631365120b5f0/image-png/Screenshot%202026-12-02%20010229.png)
Lastly i did the BOOT0 pin. In STM MCUs the chip is programmed using a debugger so the BOOT0 is pulled high to program it via UART, I2C, SPI etc and pulled low so that it runs software it has flashed in it. I used a SPDT switch for two state control, either low via GND or high to 3.3V

![](https://fabricate.hackclub-assets.com/365aecba9c58802c7b1aafa710b3f0e8c3b7d28c832dbc135779bc83da6c3de1/image-png/Screenshot%202026-12-02%20011146.png)
That's all I did for now, next I will add a clock and possibly a USB-C to the devboard

**Total time spent: 4h 30m**

# December 3, 2026: Added USB C, HSE High speed clock
<!-- fabricate:entry 4540 -->

so today I added to my schematic the connections for an external clock and a USB C serial wire debugger connection. To achieve it, I first installed STM32 MX which I got to know after I installed the STM32cubeide and to my surprise it didn't support pinout or .ioc files so I had to install MX separately.

![](https://fabricate.hackclub-assets.com/bd20d6dcdffc54ee66081c80547309f07e5142b619e23f1213653247eacf2aa6/image-png/Screenshot%202026-12-03%20183015.png)
In pinout and configuration, the left side menu I selected DEBUG for the serial wire debugger. A serial wire debugger over JTAG because we need to program it via our USB C, in general STM uses JTAG to program its chips but for my devboard USB C is the goal.

![](https://fabricate.hackclub-assets.com/930ae8f30b62bd43d49531a98f7f8186de9c8b9f7adab27a11741f4010c48a5e/image-png/Screenshot%202026-12-03%20183430.png)
Next up I added a HSE high speed clock pinout which is PH0 and PH1 on STM32 H743. A quick search and I got to know that 25 MHz is recommended for H743. and the datasheet of STM32 boards tell that external clocks need two capacitors whose cpaacitance is claculated using 2(cap of clock - stray capacitance) and for my case it came out 6.8 pico farads as I use 8p farad oscillator.

![](https://fabricate.hackclub-assets.com/efcf5cae3bcd69402bf2f2339acd328a258850651f49a9dd9e11a24f21df00e1/image-png/Screenshot%202026-12-03%20190901.png)
![](https://fabricate.hackclub-assets.com/adca39b35a2e77f9565dde57f97dc8c6bca7522737bd51480649c63d3b0f8ede/image-png/Screenshot%202026-12-03%20192114.png)
Next up for the USB serial connection, I added a USB C receptacle and wired the labels according to the pinout I created in STM32 MX

![](https://fabricate.hackclub-assets.com/6ce0e6f378924428be17b17640311d0f9d715ba75423b4170d250c0a3a6919d0/image-png/Screenshot%202026-12-03%20210006.png)
As seen, ESD protection is added so that the chip can be safe from Static. One important thing to note is that H743 MCU has built in pull up resistor so no pull up on signal wires in USB connection. Lastly I added connectors for debugging and labeled it according to pinout as well.

![](https://fabricate.hackclub-assets.com/17b6e9e111e4925c53656ece31c8e0eb531ed7cb8c00644038d10ce7d9dc27dc/image-png/Screenshot%202026-12-03%20211210.png)
Yep that's all I did today, and it surely was fun and time taking.

**Total time spent: 4h 12m**

# December 4, 2026: Wired the Power regulators
<!-- fabricate:entry 4668 -->

So today I did the most fun part which used to haunt me before. I never understood power connections correctly before. For my devboard and possibly future FC I thought of using a buck as well as LDO so that BUCK can convert battery volts to 5V and then LDO can further narrow it down to 3.3V. Starting off, I researched which buck converter would be suitable, my greedy ahh made me think , 'hmmm i will prolly use 6S for FC so why not use 32V rated buck converter' so I slected AP63205WU-7 for the Buck converter.

![](https://fabricate.hackclub-assets.com/31bbb63ef03e5fb284f2ca1af649c68d7adbafe740a3d5ac87c89b2f1a7c79b0/image-png/Screenshot%202026-12-04%20210529.png)
This converter has the power to output 5V over range of 0.3 to 32V pretty impressive it is. I referred to the datasheet of it for the wiring 

![](https://fabricate.hackclub-assets.com/33c32ddf7e16bde1a8bb5d70df4c1ecd8cb2f5ca895e6d0a0628de6e4c55ab06/image-png/Screenshot%202026-12-04%20211355.png)
And using the datasheet I wired it accordingly in my schematic.

![](https://fabricate.hackclub-assets.com/20f7b7298d1d78d97a9e289c1ff1d77edaec002900226643f5ae3304ac064513/image-png/Screenshot%202026-12-04%20212917.png)
As it is now at 5V next step was to add an LDO but a good one so I searched JLCPCB parts list and selected AP7361C-FGE-7 and funny enough it didn't had its symbol or footprint in Kicad so had to manually install that in Kicad using easyeda CLI tool (lifesaver is that tool cz it saved me headache)

![](https://fabricate.hackclub-assets.com/6a3eaa3b3a6a190357376c9885ce75536f0cea32881e9521f926fa32d9180eaf/image-png/Screenshot%202026-12-04%20205854.png)
I placed symbol and wired it following the typical wiring example from its datasheet.

![](https://fabricate.hackclub-assets.com/7761a820292bd2d981582bad2830521a12327037ff4f0a73bf3f56b9bebea7c3/image-png/Screenshot%202026-12-04%20215500.png)
One thing to notice is that I will be using it for adjusted output so I used that typical wiring example for my schematic. It uses potential divider to output 3.3V also EP and NC pins were left so EP was GNDed as it is exposed shell and NC pins were Qed as in Kicad Q key places a no connection cross. 

![](https://fabricate.hackclub-assets.com/3ff4280686764925bd6844d2ddd911422de4c82787ad7e01261e02e4adf62aba/image-png/Screenshot%202026-12-04%20215007.png)
That's all I did today and it was sure FUN for me. Hope to take this to FC but I will be happy eniugh to complete it as a devboard!

**Total time spent: 4h 48m**

# December 6, 2026: Connectors, IMU, Barometer and motor connections
<!-- fabricate:entry 4821 -->

Today I did the thing that makes a devboard into an FC. I added an IMU and a Barometer to my schematic making routing in future more difficult (aghhhhh) so I added BMP388 Barometer from Bosch as it is to be nice in a FC and pretty cool specs, its a 10 pin component using I2C protocol from STM32 board. For IMU I selected BMI270 a 14 pin component. 

![](https://fabricate.hackclub-assets.com/85cd2cc65365c04a0a8d92d27931b70ffc43e51df002307d5302a7542d3e8858/image-png/Screenshot%202026-12-06%20021051.png)
![](https://fabricate.hackclub-assets.com/4c605f8b98bdb209cb3536584499cb7bbe904c2be3945ce94d8d73a63527b81e/image-png/Screenshot%202026-12-06%20024735.png)
using VS code and easyEDA i easily added footprints and symbols to my Kicad project and placed symbol on schematic. next i needed to set up the MCU pins in STM32H743vit6 using STM MX ide. So IMU needed SPI interface and I selected relevant pins 

![](https://fabricate.hackclub-assets.com/b0019b2401487a92df5c1ceb499cf9c34644ff726d382aed7d4880c7cd7ad95c/image-png/Screenshot%202026-12-06%20023042.png)
the IMU gets a filtered 3.3V for better noise suppression and the CS pin is chip select which tells MCU that this is the IMU and it uses SPI protocol. 

![](https://fabricate.hackclub-assets.com/4b4c5504f0736f40ac5f018cc55df70aaaa15a8356a39c593de42f336261abe9/image-png/image.png)
For Barometer the protocol is I2C and uses the same filtered 3.3V rail from IMU

![](https://fabricate.hackclub-assets.com/18578973d0d87c78eb8ff1fd9dffc91e3cbf861a4b9330e342b5b2b4de584245/image-png/Screenshot%202026-12-06%20030624.png)
next up I needed connectors for GPS, ESC telemetry, Receiver and DSHOT signals and servo PWM controls as this is supposedly an FC so I added relevant labels according to STM32MX pinout 

![](https://fabricate.hackclub-assets.com/1263b68c963b3738f45e153602ee0eb0864a3965b9a7f83db1e5b9dbade290b8/image-png/Screenshot%202026-12-06%20033229.png)
USART for GPS and receiever and UART for VTX and ESC. For motors a timed signal is needed for that time chanels were slected in STM ide and two TIM1 and TIM4 four channels each for DSHOT and Servo respectively.

![](https://fabricate.hackclub-assets.com/7d199e35d99a88698e482a24facc155dc32abe6632e3443401ffecef402661c0/image-png/Screenshot%202026-12-06%20034820.png)
![](https://fabricate.hackclub-assets.com/dfd42f365b3c1012ab483602534de369b8a80e00922abf7e818db8518b26627c/image-png/Screenshot%202026-12-06%20040323.png)
That is all I did today and hope to make it better tomorrow, wish me luck on routing cz I feel it in my veins the misery and pain au choclat!

**Total time spent: 5h 42m**

# December 13, 2026: Placing the final SD card and Volt and Current sensing
<!-- fabricate:entry 6082 -->

I finally placed all the compononents on the schematic today, ending with a micro SD connector pin. I started by adding a voltage sensing and current sensing pins. It makes it easier to debug. 

![](https://fabricate.hackclub-assets.com/72371e365b62567b4c68c2b9ec160f5b2926d82f8d8575e7d0ff57770e56df8e/image-png/Screenshot%202026-12-13%20013005.png)
this is the micro SD card placement which is a molex 105162 0001 card slot. Its schematic was a bit iffy so I searched on google to match the pinout, thankfully it was alright and I didn't had to remake it in Kicad. 

![](https://fabricate.hackclub-assets.com/c444fc62c779aae1d4a20a1a3887f93e6121921e791f80f63ed57d3f5cc02ca3/image-png/Screenshot%202026-12-13%20004910.png)
this is the current and voltage sensing attached to relevant pins which were slected through STM32MX. The divider ratio for Voltage sensing is 9.33 which comes out by (100k + 12k) / 12k resistor placed. The current sensing will use external hall sensor or a current sensing ESC as the power from battery is too high for it to be sensed directly by the chipset. If I did that it would burn my chip in no time. And one thing I learned is that current and volatge sensing need ADC pins like i thought current and volatge were in digital domain. lastly I added one more UART pin for any preferred connection and with that the schematic journey ends and now footprint assignment. For some specific high rating caps different package was selected but rest remain 0402 package 

![](https://fabricate.hackclub-assets.com/abba99f86128443a7ba2797a5626c5098fe3ad7991e679f19d4bc19c49a4efd9/image-png/Screenshot%202026-12-13%20022525.png)
I hope I didn't mess up! Wish me luck and all the best to anyone building and grinding!

**Total time spent: 4h 48m**

# December 14, 2026: clearing the ERC and assigning final Footprints
<!-- fabricate:entry 6182 -->

Yea today I finally assigned all the footprints and resolved ERC electrical rules checks in KiCad. Starting with assigning resistors and clock Y1 its respective footprint, then while assigning footprint to switches, i realized that a switching button is a problem so I replaced it with tactile switch.
![](https://fabricate.hackclub-assets.com/eda070f3e8bae84b133a2fe8b7836fcdd74e98334afb7ea9fd765183306d0dd5/image-png/Screenshot%202026-12-13%20234838.png)
![](https://fabricate.hackclub-assets.com/5a058e5f93b1b20f77f2f50a351f13694392c4f0e89abb4defa966552fab3941/image-png/Screenshot%202026-12-13%20234929.png)
Now one ERC check that two VCAP pins can't be tied togetther 

![](https://fabricate.hackclub-assets.com/20189bc47ecaef33527f41d04879b4d320bef52920624952422890e6af269397/image-png/Screenshot%202026-12-13%20235155.png)
each requires a cap for decoupling so I seperated there wires in schematic although this is also right electrically but just for ERC.

![](https://fabricate.hackclub-assets.com/3c7eceeb4d8469a68cf9106bf4d7a4e6f3126357a3d77e71d0b0e9efd359e9a8/image-png/Screenshot%202026-12-13%20235440.png)
some Caps are different sizes and some connectors were different sizes so their footprints were assigned seperatley

![](https://fabricate.hackclub-assets.com/a931e9b463ad5789fa442c9174d63653a926152720f0e76fe276226c1406b5fe/image-png/Screenshot%202026-12-13%20232631.png)
![](https://fabricate.hackclub-assets.com/b4590b6e8e8d2b8cdc1d8789bd0968a74a1e72264db75d62a122a0cd7b38cf0c/image-png/Screenshot%202026-12-13%20233204.png)

**Total time spent: 1h 36m**

# December 15, 2026: Placed the MCU, IMU and their caps!
<!-- fabricate:entry 6385 -->

Today, I placed the components or footprints in PCB editor in Kicad 10. To do this I first tweaked the settings of the PCB editor according to my needs. For a FC a 4 layer stack is ideal so going to board setup, I selected 4 layer and the board thickness to be 1.6mm. Then I set the Net classes for Power and high power rails which use 0.5 and 2mm rails.

![](https://fabricate.hackclub-assets.com/edb28413c0274b35525502a7405cde8d7af943f13e89458759307b48cec10b1b/image-png/Screenshot%202026-12-15%20180641.png)
![](https://fabricate.hackclub-assets.com/1857210f877054654745221ec24b04f921ebf1614ad621d2eb470468cb29c5af/image-png/Screenshot%202026-12-15%20180840.png)
![](https://fabricate.hackclub-assets.com/5a61fb61e653e3e7a82749c6d72b2d24d118ea17803895317e7615b37f2249f7/image-png/Screenshot%202026-12-15%20183446.png)
So moving on, the first thing is to make the board outline, using edge cut feature I drew a 50 by 50 rectangle for board size, then placed the holes on four corners. Placing the MCU is the most important part as it makes it really easy to route later (hopefully ^^) so I centred the board and placed MCU 25mm from both top and bottom of board. The next most imp thing is decoupling caps, so I opened my schematic and in Kicad it makes it really easy to select parts, I js clicked on the part in schematic and it got highlighted in the PCB editor.

![](https://fabricate.hackclub-assets.com/f1ac02f4fb110bddd3c005c9196a33d32b34dec92f49146f1e80e076f20ca0c4/image-png/Screenshot%202026-12-15%20192523.png)
The 100n caps need to be closer to the pin and bigger bulk decouple caps can be placed farther. So moving on to the Clock, I placed it on the left side of the MCU near to its pin. Also placed the filtering for VDDA pin which needs a ferrite bead

![](https://fabricate.hackclub-assets.com/0c02953db49a2991833159919ebbae15e05de2f373802505ec42522f091a0d93/image-png/Screenshot%202026-12-15%20193405.png)
Next I placed the IMU, currently it is on front layer but later I will place it on the back and at dead centre for accurate measures, yea! it will sit right beneath the MCU. I placed its power filtering with it and with that todays session ended!

![](https://fabricate.hackclub-assets.com/6d78eb29f694ccd4ef8e56c1f83924491d2ae04ec67eedff713d938056c72a85/image-png/Screenshot%202026-12-15%20195230.png)
Here is a 3D view of parts placed thus far, ooh and I also placed the current sense and Voltage sense caps along with Boot pin switch and reset pin switch.

![](https://fabricate.hackclub-assets.com/ef7676c5312e0b696569935597831ba0cc4671be19f5782becdad94deddb8289/image-png/Screenshot%202026-12-15%20195425.png)

**Total time spent: 3h 48m**

# December 17, 2026: Placed the BMU, SWD (serial wire debug), power and the USB!
<!-- fabricate:entry 6576 -->

Almost all parts are placed with only SD card and some peripherals remaining, so first off I started by moving  the IMU to the back side and dead centre of the board right below the MCU. then the next step was generally to place any part and its components, so I placed the USB C connector footprint to the right of MCU according to ratlines (its pretty much guess work)

![](https://fabricate.hackclub-assets.com/08d6102a236f3d5b4a5c4162c1f814f38396f1dd4cdc08f08aa5be5c59c33dae/image-png/Screenshot%202026-12-16%20210037.png)
![](https://fabricate.hackclub-assets.com/5ef0757e37f95211fb34eb480ad6639b6fe8e64614a95d7e143fca37ecb9b140/image-png/Screenshot%202026-12-16%20212722.png)
![](https://fabricate.hackclub-assets.com/998aa4565f00b296a682b98fee747ab2038b924f72a4c4d346a8c0f5a6cd2d2c/image-png/Screenshot%202026-12-16%20212857.png)
The larger capacity caps can be placed farther so I adjusted the placement for more space near the MCU to help make routing easier. SO next I picked the Buck converter and placed it on front face bottom right, I will later adjust it but for now it is fine and as far from BMU and IMU so yea it is what it is. Yea before that, I placed the XT 30 connector pin to take power from Battery in, I placed it right below MCU about 23 points negative Y direction from centre.

![](https://fabricate.hackclub-assets.com/d6de587b97b30ee23bd2f54a4089d149e1352199eafccc28d4666a1f428d2b68/image-png/Screenshot%202026-12-16%20223712.png)
![](https://fabricate.hackclub-assets.com/351a7ecb6b6f3fe284c369d8576cf3a36a12d3068caff5c5ca253248cb1406da/image-png/Screenshot%202026-12-16%20224537.png)
I ended today's session by placing the LDO after the Buck converter

![](https://fabricate.hackclub-assets.com/ecbfe22ad2e5edf6e90541d0c70d7f210ad34b82319ea36686f3f2ed9afaff8b/image-png/Screenshot%202026-12-16%20224632.png)

**Total time spent: 4h 42m**

# December 23, 2026: Routing done, DRC ddone
<!-- fabricate:entry 7431 -->

Today, finally I completely routed the whole FC and its GND, power and all the other component pads. It was really messy with all the winter preps going. At first I placed the parts, then started to route essential and important components such as the USB which needed a differential route pair for signal integrity. Then I did the clock routing followed by all the decoupling and VDD capacitors and voltage regulator wiring. One thing to note is that it is a 50 by 50 four layer PCB because it essentially required IMU to be dead centre.

![](https://fabricate.hackclub-assets.com/b0ce06ca6c0ee5bdbaf158c2a08ce8297adf3281c574273056e76d38ba9b7afa/image-png/Screenshot%202026-12-18%20180958.png)
![](https://fabricate.hackclub-assets.com/56e5524966cb46f9d72a695fdb8eb2ce5736e863648d0bef40f1a47aab002112/image-png/Screenshot%202026-12-18%20184205.png)
![](https://fabricate.hackclub-assets.com/27c2f0f5f184c2a6a4513859d79ad2164500517e2b35b4aeee622074958a1fc8/image-png/Screenshot%202026-12-18%20193416.png)

After a lot of troubleshooting, I realized that it was gonna be hit and trial until the best way to route all the connections was used. The board setup essentially made it easy to route

![](https://fabricate.hackclub-assets.com/af2a150978981f4ba99e7e7280bcf21e97c167bd9b772a380cd8b0e514f48a75/image-png/Screenshot%202026-12-18%20180057.png)
![](https://fabricate.hackclub-assets.com/393499983a3f3662152c3639fabcfa25dfa13dd3ed5e8760cfb4ed00b226bebd/image-png/Screenshot%202026-12-18%20180425.png)
I used a 0.6mm dia and 0.3mm hole for vias. The middle two copper layer are solid and Front Back copper layers are thermal relief copper. I tried using Freerouting but failed miserably, which wasted some of my time as well. I ended filling all the zones using vias and tweaking the zone properties in the zone manager

![](https://fabricate.hackclub-assets.com/b38451866eea69943034d7f722cbce2aa6e22948363e17de664768f0963a1893/image-png/Screenshot%202026-12-23%20010358.png)
In the end, DRC gave 87 errors, which I resolved each and got to a nice 0 errors. These were mostly zone and GND errors

![](https://fabricate.hackclub-assets.com/b03f7aa38e7669746e13c61f36e43693686a83dba4f268214e4a1f5d5b724bfd/image-png/Screenshot%202026-12-23%20025544.png)
![](https://fabricate.hackclub-assets.com/2ca6e33a0a5450e1a2685054ea6e0ead51439e26db47d48dbd35ead556c7dd68/image-png/Screenshot%202026-12-23%20024504.png)
![](https://fabricate.hackclub-assets.com/a116bb6571a45fd9091710217ed6416671d7f5cf060440f08769746c554a9e61/image-png/Screenshot%202026-12-23%20024604.png)
Thanks for reading all way through! nighty night!

**Total time spent: 8h 36m**
