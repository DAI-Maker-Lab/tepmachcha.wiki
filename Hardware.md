The bill of materials for Tepmachcha includes:

* The [**Seeeduino Stalker v3.0**](http://www.seeedstudio.com/wiki/Seeeduino-Stalker_v3) Arduino-compatible microcontroller board. The Stalker is not the most commonly available Arduino-compatible board, and to be honest, the English documentation -- while much improved over the last year -- is not perfect. But its optimization for low-power operation; inclusion of a solar battery charging circuit, real-time clock (RTC), and XBee socket; and reasonable price make it a good choice for Tepmachcha. 
* The [**Adafruit FONA 808**](https://learn.adafruit.com/adafruit-fona-808-cellular-plus-gps-breakout/overview) cellular breakout board. There are less expensive GSM boards on the market, but Adafruit's standard of documentation, support, and community are difficult to beat. We use the 808 rather than the slightly cheaper 800 because it supports SSL, which RapidPro requires.
* The [**Maxbotix MB7363 HRXL-MaxSonar-WRLS**](http://www.maxbotix.com/Ultrasonic_Sensors/MB7363.htm) sonar. 
* [A simple custom PCB](https://oshpark.com/shared_projects/et6LqUSw) to connect the various parts. This is optional but keeps everything neat and connected inside the enclosure.
* An [**XBee XB24-AWI-001**](http://www.digikey.com/product-detail/en/digi-international/XB24-AWI-001/XB24-AWI-001-ND/935965) radio enables wireless reprogramming in proximity to the unit. Because the units are generally installed in places that are not easy to get to, taking them down and opening them up to flash updated firmware is a real pain. But the XBee can be tempremental; it costs money, uses power and there is a fair amount of code supporting its use, so a non-crazy person might elect to exclude it.
* A **power subsystem**. The Stalker has a charging circuit, but a [LiPo battery](https://www.adafruit.com/products/1781) and a [solar panel](https://www.adafruit.com/products/500) are required; the solar panel will probably have to be spliced onto a [JST-PH 2mm connector](https://www.adafruit.com/products/261) to plug into the Stalker.

The complete bill of materials is included in the repository.

## Building Tepmachcha
### Tools
To build Tepmachcha exactly as specified in the repository, you will need:

* A soldering iron and solder.
* A drill to make holes in the enclosure and: 
	* a 1" bit for the sonar
	* a 1/4" bit for the cellular antenna
	* 1 1/8" or 4mm bit for the solar panel cable
* Duct seal, plumber's putty, or other waterproof sealant for the solar panel cable's entrance into the enclosure.

### How to Solder
There are many good tutorials on how to solder on the internet, including:

* The [Sparkfun How to Solder guide](https://learn.sparkfun.com/tutorials/how-to-solder---through-hole-soldering)
* The [Adafruit Guide to Excellent Soldering](https://learn.adafruit.com/adafruit-guide-excellent-soldering/tools)
* Mitch Altman's [comic book](https://mightyohm.com/files/soldercomic/FullSolderComic_EN.pdf)

### Soldering Grove Cable to Sonar
If necessary, cut and strip the wires from the Grove cable. The pads on the sonar are numbered 1-7, starting from the square pad. The Grove cables wires should be soldered as follows:

* Yellow -> 2 (goes to pin 7 on the Stalker)
* White -> 4 (goes to pin 8 on the Stalker)
* Red -> 6/V+
* Black -> 7/GND

![Sonar with Grove cable](https://raw.githubusercontent.com/DAI-Maker-Lab/tepmachcha/master/photos/sonar_solder.JPG)

### Configuration Pads on Stalker
The Seeeduino Stalker has several configuration options that can be changed by connecting pads on the bottom of the board, or severing connections already in place. (Note that these instructions are for the Stalker v3.0; other versions have different configuration options.)

Solder the pads marked P3 together (to enable RTC interrupts -- see the [Stalker documentation](http://wiki.seeedstudio.com/wiki/Seeeduino-Stalker_v3)), and do the same for P1 (to enable control to the XBee power pin), as in the photo. 

![Connecting the P1 and P4 pads with solder](https://raw.githubusercontent.com/DAI-Maker-Lab/tepmachcha/master/photos/P1-P3_pads.JPG)

The pads marked "WIRELESS_PROGRAMMING" near the XBee socket are already connected by a thin strip of copper; it's not a bad idea to solder these together to make sure that connection is solid.

### Printed Circuit Board
All of the components used are through-hole. Some of the headers on the board are a little bit close together and so are a little tricky to solder. We have found the best order to be:

1. *Solder the headers onto the FONA*. Placing the headers in a breadboard will keep them perpendicular to the board and generally make this process easier.
2. *Attach the FONA to the board via the mounting holes*. Place the spacer between the two boards and then push the socket-cap screw through to hold it in place, securing with the nut. Repeat for the other mounting hole. Tighten securely.
3. *Solder the FONA headers to the Tepmachcha circuit board*. The mounting screws will hold this steady and at a 90 degree angle to make this easy. 
4. *Cut headers to size and fit into the Stalker*. See photo. The female headers on the Stalker are sometimes soldered at slightly eccentric angles, so using the Stalker to hold the headers as you solder them will ensure they will fit easily. 

![Headers in Stalker](https://raw.githubusercontent.com/DAI-Maker-Lab/tepmachcha/master/photos/stalker-headers.JPG)

5. *Solder the headers to the Tepmachcha board*. This will be a little tricky because the FONA doesn't leave a lot of space to work, but doing it the other way around gives you the same problem soldering in the FONA.
6. *Solder the Grove connector to the Tepmachcha board*. Note the configuration on the silkscreen of the board. Some tape will help hold the connector perpendicular and flush to the board while you solder.

### Enclosure
You will need to drill holes in the enclosure's cover to accommodate the sonar and the GSM antenna. Use the interior mount to determine where to position the holes, keeping in mind that you will need space to place a locknut around the sonar.

You'll also need a small hole in the body of the enclosure for the solar panel cable. The panel only fits on the panel mount one way, and the enclosure body fits on the panel mount one of two ways, so be sure to lay them out on the panel mount to ensure you drill on the correct corner so that the cable will reach. 

### Interior Mount
If using the laser-cut mount, you will need to attach spacers to give the sonar clearance, as shown in the photo. The 3D-printed mount has the spacers built in. You can then attach the Stalker to the spacers or 3D-printed mount. 

![Spacers on mount](https://raw.githubusercontent.com/DAI-Maker-Lab/tepmachcha/master/photos/spacers_interior.JPG)

The battery can be attached to the laser-cut mount with zip ties. The 3D-printed mount includes a battery holder.

Attach the mount to the enclosure cover with the heavy duty hook-and-loop fasteners.

### Splicing the Solar Panel Connector
The solar panel terminates in a barrel connector; the Stalker expects a JST-PH 2-pin connector. You'll have to cut off the barrel connector and splice on the JST. 

![Cut the barrel connector](https://raw.githubusercontent.com/DAI-Maker-Lab/tepmachcha/master/photos/cut_barrel.JPG)

Cut the wire as close to the barrel connector as possible to give you the most wire to work with. Carefully cut the outer insulation to expose a good length of the interior wires without nicking their insulation. 

![Expose interior wires](https://raw.githubusercontent.com/DAI-Maker-Lab/tepmachcha/master/photos/expose_wires.JPG)

Strip the ends of the interior wires. Place a length of heatshrink tubing over the exterior insulation, pulling it well away from the exposed interior wires. 

![Stripped interior wires; heatshrink tubing](https://raw.githubusercontent.com/DAI-Maker-Lab/tepmachcha/master/photos/stripped_solar_heatshrink.JPG)

Strip the ends of the JST connector's wires and put heatshrink tubing over each. 

![Stripped JST wires with heatshrink](https://raw.githubusercontent.com/DAI-Maker-Lab/tepmachcha/master/photos/jst.JPG)

Twist the positive JST wire around the positive solar panel wire. Do the same for the negative wires. Apply solder. 

![Spliced wires](https://raw.githubusercontent.com/DAI-Maker-Lab/tepmachcha/master/photos/splice.JPG)

Pull the heatshrink on the JST connector over the exposed wire and apply heat from a heat gun or lighter. Then pull the heatshrink from the solar panel wire over the whole assembly and apply heat again.

### Mounting the Solar Panel and Enclosure
We fabricate the solar panel mount from laser-cut 3mm polypropylene, but thick sheet metal cut from a template would work fine.

Remove the black mounting screws from the solar panel and place the panel on the mount, replacing the mounting screws. It should be obvious which direction the panel fits.

Screw the enclosure onto the mount. It fits one of two ways. The enclosure will be suspended from the mount by means of these screws, so make sure to use washers and tighten appropriately. Threadlock is a very good idea.

Pull the solar panel wire into the enclosure and cover the outside of the hole with a generous amount of duct seal. Put a smaller amount of duct seal on the interior.

Plug the solar panel connector into the socket labeled "SOLAR" and the battery into the connector labeled "LIPO_BAT" and you are ready to mount!

## Placement
The unit should be placed on a stable platform over the river, canal, or stream you wish to monitor. Bridges are good candidates, because they enable you to get over the deepest part of the stream and thus collect data over the full range of depth. Bridges usually have posts for guard rails or other features that a harness can be fabricated to attach to without drilling. We have also fastened units to the sides of canals with a masonry drill with good results.

The solar mount was designed to be mounted on the underside of a pipe, and can be turned in several different directions to accommodate the optimal solar exposure.

![Mounting example](https://raw.githubusercontent.com/DAI-Maker-Lab/tepmachcha/master/photos/mount_example1.jpg)

![Mounting example](https://raw.githubusercontent.com/DAI-Maker-Lab/tepmachcha/master/photos/mount_example2.jpg)

![Mounting example](https://raw.githubusercontent.com/DAI-Maker-Lab/tepmachcha/master/photos/mount_example3.JPG)

The MB7363 has a maximum range of 10m and a minimum range of 50cm, so consider this in choosing a site.

Obviously you should obtain the appropriate permissions before attempting to mount the device.