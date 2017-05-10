The Tepmachcha code is C++ in the Arduino style, written with an emphasis on understandability rather than technical optimization. 

### What Tepmachcha Does: The Long Story
On startup, Tepmachcha checks its battery voltage. If the voltage is less than 3.5V, the unit assumes that it is recovering from a shutdown due to a dead battery, and goes to sleep to give the battery an opportunity to charge. Starting the cellular module with a weak battery would probably kill the battery again, potentially trapping the unit in an infinite loop. If sleeping due to insufficient voltage, Tepmachcha will wake once per hour to check whether the voltage has crossed the threshhold.

Knowing the current time allows the unit to collect data at predictable and sensible intervals (i.e., every hour on the hour; every fifteen minutes at :00, :15, :30, :45; etc.). It is also used to set the windows during which the XBee radio will be powered. So once the unit has started with sufficient voltage, it turns on the cellular module and attempts to get the current date and time from the GSM location service; failing this it will attempt to get the time from an [NTP server](https://en.wikipedia.org/wiki/Network_Time_Protocol). If either method is successful, the time is written to the RTC which will keep track of it from that point. If both methods fail, the RTC's existing settings will be retained. The code does not support daylight savings adjustments; all times are assumed to be local standard time. The GSM module is then turned off to save power.

The XBee radio is turned on for one hour following startup to facilitate installation. This having been done, the unit is put to sleep to save power, and startup completes. 

The *loop()* then begins, and will repeat indefinitely. The interrupt from the RTC will wake the unit once per minute, at which time Tepmachcha will take the mathematical mode of seven sonar readings, in order to reduce any possible noise or errors in reading data. If any new alert threshholds have been reached, an upload will be made and the IVR system will be triggered. Note that if the sensor reading shows a target within 55cm of the sensor, this is ignored for the purposes of setting alert status, because the 10m sonars used for Tepmachcha have a 50cm minimum range, and a 50cm reading likely indicates the sensor is blocked or is in some other error mode.

If no new alert threshholds have been reached, the unit checks to see if a routine upload is scheduled. If not, the unit goes back to sleep until the following minute.

If an upload is scheduled, the cellular module is turned on and attached to the GPRS network. The unit will try up to three times to send data to the server.

Tepmachcha then checks incoming SMS messages. If any match a recognized command password, that function is implemented. The commands that can be triggered by SMS are:

* **XBee radio activation**. Turn the radio on for one hour. A reply SMS will be sent with confirmation and the time at which the radio will be turned off.
* **Clear yellow or red alert**. If the string to clear yellow or red alert status is matched, then that status is cleared for the specified zone (from red to yellow or yellow to green, as appropriate). A reply SMS will be sent with the resulting status for all zones.

Messages not containing a trigger string are ignored. All messages are deleted to leave the slate clean for the next check.

Finally, the current time is checked against the schedule for turning the XBee radio on or off. In addition to responding to specific requests to turn this on by SMS, there is a daily window for this set in the configuration section, and the radio is left on for one hour at startup to facilitate installation. Power to the XBee is set accordingly and then the unit goes to sleep, returning to the beginning of the *loop()* when the RTC interrupt triggers.

### Customizable Attributes
Attributes that should be customized for each unit or user are placed at the top -- many users can get away without looking at anything below the dashed line. The attributes you should be prepared to mess with are:

* *PUBLIC_KEY*. The public key for the Phant stream you plan to publish to.
* *PRIVATE_KEY*. The private key for same.
* *API_TOKEN*. Your API token for the RapidPro instance you will be using.
* *TARGETCONTACT*. RapidPro expects you to pass a target phone number or contact to a flow in order to trigger it through the API, even if, as in this case, you plan to send the flow to a whole group. Put the UUID of a contact -- perhaps a dummy contact -- in the attribute to satisfy the requirement for a target.
* *SENSOR_HEIGHT*. The height of the top of the octagonal gasket on the sonar unit, with respect to the stream *bed*. Tepmachcha needs to know how high it's mounted in order to determine a stream's height based on the distance.
* *UTCOFFSET*. The number of hours, positive or negative, separating UTC from local time. Tepmachcha does not support daylight savings time.
* *XBEEWINDOWSTART*. The hour at which to power up the XBee radio to provide a daily wireless reprogramming window.
* *XBEEWINDOWEND*. The hour at which to end the window.
* *INTERVAL*. The interval, in minutes, between data uploads. The interval must be less than 60 minutes.
* *BEEPASSWORD*. The password to turn on the XBee radio by SMS.
* *CLEARYELLOW*. The password to clear a yellow alert for a given zone. The zone number must immediately follow the password in the SMS: i.e., *CLEAR_YELLOW_PASSWORD0*.
* *CLEARRED*. The same for clearing red alerts.
* *ZONES*. The number of zones to establish.
* *yellow*. The yellow alert level, in cm, for each zone. 
* *red*. As above, but for red alert levels.
* *yellowFlow*. The flow UUIDs for the RapidPro flows to trigger for each zone's yellow alert.
* *redFlow*. As above, but for red alert flows.
* *alert*. The alert status for each zone, i.e., G for green, Y for yellow, and R for red. All you have to do here is make sure that all zones are populated with a 'G'.
* *sendYellow*. The flags that will trigger a yellow alert. All you have to do here is make sure that all zones are populated with "false".
* *sendRed*. As above, but for red alerts.

The *fonaOn()* function includes a declaration of an APN which you may need to alter (or eliminate) for your local GSM provider. (Search for *fona.setGPRSNetworkSettings*.) You may need to alter the URL in the *ivr()* function for RapidPro instances not hosted by Ilhapush. (Search for *AT+HTTPPARA=\"URL*.)