

### Summary: 
On July 7, 2020 I tried to connect the comma panda to my 2003 Ford F150 to view CAN channels. 
Unfortunately, the comma panda was not able to see any channels. 

Still as an exercise, I wanted to outline what I did and capture it in GitHub wiki format. 


### Plug panda in to laptop over USB to check it connects to computer. 
**Step 1:** <br /> 
I used a [Male-Male USB cable](https://www.amazon.com/gp/product/B01KRO8D20/ref=ppx_yo_dt_b_asin_title_o03_s00?ie=UTF8&psc=1) with a [USB A to USB C dongle](https://www.amazon.com/gp/product/B01GGKYXVE/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) adapter to plug the white panda into my 2019 Macbook Air.  When I did I saw a blue LED flash briefly and then a redlight flashing at 0.9 seconds starts.  This is the "heartbeat" light and I think it just means the panda is powered on, but is not receiving CAN Data.
<img src="images/Panda_Test_F150/connecting_panda_red_light.png" width="600">

**Step 2:** <br />
With chrome browser on the page `https://my.comma.ai/cabana/`when I connected the panda I get a display saying that chrome recognizes the panda and wants to load [cabana](https://community.comma.ai/wiki/index.php/Cabana)
<img src="images/Panda_Test_F150/chrome_recognize_panda.png" width="600">
