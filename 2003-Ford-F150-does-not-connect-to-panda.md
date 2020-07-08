

### Summary: 
On July 7, 2020 I tried to connect the comma panda to my 2003 Ford F150 to view CAN channels. 
Unfortunately, the comma panda was not able to see any channels. 

Still as an exercise, I wanted to outline what I did and capture it in GitHub wiki format. 


### Plug panda in to laptop over USB to check it connects to computer. 
**Step 1:** <br /> 
I used a [Male-Male USB cable](https://www.amazon.com/gp/product/B01KRO8D20/ref=ppx_yo_dt_b_asin_title_o03_s00?ie=UTF8&psc=1) with a [USB A to USB C dongle](https://www.amazon.com/gp/product/B01GGKYXVE/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) adapter to plug the [white panda](https://comma.ai/shop/products/panda-obd-ii-dongle) into my 2019 Macbook Air.  When I did I saw a blue LED flash briefly and then a redlight flashing at 0.9 seconds starts.  This is the "heartbeat" light and I think it just means the panda is powered on, but is not receiving CAN Data.<br /> 
<img src="images/Panda_Test_F150/connecting_panda_red_light.png" width="600">

**Step 2:** <br />
With the chrome browser open to the page `https://my.comma.ai/cabana/` as I am connecting the panda, I get a display saying that chrome recognizes the panda and wants to load [cabana](https://community.comma.ai/wiki/index.php/Cabana). I clicked this pop up box to begin the cabana web program.<br /> 
<img src="images/Panda_Test_F150/chrome_recognize_panda.png" width="600">

**Step 3:** <br />
Next I want to select **_Launch Realtime Streaming_**. In this example I am trying to see data streaming on the OBD_II port on my 2003 Ford F150.<br /> 
<img src="images/Panda_Test_F150/cabana_options.png" width="600">

**Step 4:** <br />
Next I need to select a .dbc file, which is like a decoder ring for labeling CAN parameters so they can be human readable.  Unfortunately, I don't know if there even is a .dbc file for the 2003 Ford F150 in Open_DBC.  The closest thing I can find is a /...bodycan_2011.dbc file, which is probably not going to be right, but it won't stop data, so it's ok if this is wrong. <br />
<img src="images/Panda_Test_F150/cabana_dbc_select.png" width="600">

**Step 5:** <br />
I now am seeing the cabana connected to the panda, however, because there is no vehicle present, we don't see any data, (however it doesn't work later on the vehicle either, but this is just a demonstration so fyi, this is where data will load) Here is an example of what cabana in action is supposed to look like, [demo](https://my.comma.ai/cabana/?demo=1)<br />
<img src="images/Panda_Test_F150/blank_cabana_screen.png" width="600">

### Plug in panda and run cabana on 2003 Ford F150.

**Step 1:** <br />
On the F150 the OBD_II port is located in the Driver's side footwell by one's right foot. Here is a photo showing it with the panda plugged into the port. <br />
<img src="images/Panda_Test_F150/OBD_II_panda_wide.png" width="600"><br />
<br />
Here is a side by side comparison of what the port looks like without the panda connected. And using the pinout diagram below you can see which communication protocols are present on the 2003 Ford F150. You can see very plainly that the 2003 F150 is missing the CAN Bus High and CAN Bus Low pins. This is common for vehicles made pre-2008. The comma panda does not support J1850.<br />
<img src="images/Panda_Test_F150/OBD_II_port.png" width="600">
<img src="images/Panda_Test_F150/OBD2-Connector-Pinout.png" width="600">

**Step 2:** <br />
Repeat the steps to get comma panda connected over usb to the computer and we get the same response as before with no messages being displayed. We have a root cause in that we are missing the correct CAN pins for the comma panda to operate.  Must be > 2008 MY at minimum to see data on the panda. <br />
<img src="images/Panda_Test_F150/blank_cabana_screen.png" width="600">

The end. <br />
<img src="images/Panda_Test_F150/f150_exterior.png" width="600">







