This page is listing currently known devices with the corresponding values to use in configurations, Data Point IDs and others


## Socket
|Name|Brand|Product Key|Firmware|Type|ID(on/off)|Current|Power|Voltage|
|---|---|---|---|---|---|---|---|---|
|[SP22](https://www.teckinhome.com/sp22)|Teckin|keyehvch4nnwqscm|1.0.1|smart|1|18|19|20|
|[BNC-60](https://www.bn-link.com/collections/wifi-outlets/products/bn-link-smart-wifi-outlet-hubless-with-energy-monitoring-and-timer-function-no-hub-required-white-compatible-with-alexa-and-google-assistant-3-pack)|BN-LINK|rjz4osoyyvsxqtno|1.0.3|smart|1|18|19|20|

## Lights
|Name|Brand|Product Key|Firmware|Type|ID(on/off)|Color Mode|Brightness|Color Temp|Color|Scene|Max Brightness|Min °K|Max °K|Music Mode|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|[Bulb E27](https://www.calex.eu/en/products/product/LEDNLE27A60-8-5W-2200-4000SMDSMART/)|Calex|keyx7semxnwsecug|1.0.1|RGBCW|20|21|22|23|24|25|1000|2200|4000||
|[GU10](https://www.calex.eu/en/products/product/LEDREFGU10-5W-2200-4000kSMDSMART/)|Calex|keyx7semxnwsecug|5.2.1|RGBCW|20|21|22|23|24|25|1000|2200|4000||
|GU10|LSC Smart Action|keymhedstsqgpyrq|5.0.9<sup>(V2.0)</sup>|RGBCW|1|2|3|4|5|6|255|2700<sup>(1)</sup>|6500<sup>(1)</sup>||
|Led Strip|LSC Smart Action|keyahg5r8f5j4psn|1.0.4|RGBCW|20|21|22|23|24|25|1000|2700|6500|X<sup>(2)</sup>|
|Bulb E27|Teckin||1.6.1|RGBCW|1|2|3|4|5|6|255|2800|6200||
|Led Strip|Etersky||1.4.0|RGB|20|21|||24|25|||||
|[Wipro 20 W Smart LED Batten (RGB)](https://www.wiproconsumerlighting.com/products/garnet/batten/wipro-next-smart-batten)|Wipro|keyfm7948n9gxnu8|1.0.3|RGBCW|20|21|22|23|24|25|1000|2700|6500||

(1) Official specifications, seem not realistic, (2) Music mode is using phone mic through app

## Dimmer (as light)
|Name|Brand|Product Key|Firmware|ID(on/off)|Brightness|Max Brightness|
|---|---|---|---|---|---|---|
|[Dimmer](https://www.feit.com/product/smart-wi-fi-dimmer/)|Feit Electric|tebc75erlgslgpn5||1|2|1000|

## Diffuser (as fan and light)
|Name|Brand|Product Key|Firmware|Type|Fan ID(on/off)|Fan Speed|Speed low|Speed high|Light ID(on/off)|Color Mode|Color|Max Brightness|Scene|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|[BW-FUN3](https://www.blitzwolfeurope.com/BlitzWolfBW-FUN3-Smart-Aroma-Diffuser)|BlitzWolf|6dwaaq5egthwitlb|3.3|Fan+Light|1|2|`small`|`large`|5|6|8|255|6<sup>(1)</sup>|

(1) workaround `This adds effect, when choosing one of the effects, it starts "colorful" and you can stop it only by turning the light off and on`

## Where to find these informations:
- Firmware can be found in the device information in the Tuya App.
- Product Key is available in Home Assistant > Configuration > Devices > Model