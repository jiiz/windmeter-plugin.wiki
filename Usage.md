#Windmeter plugin usage

###FMI API key
Windmeter plugin requires an FMI API key in order to retrieve weather station measurements from the FMI open data API. You can get a key by registering on [FMI website](https://ilmatieteenlaitos.fi/rekisteroityminen-avoimen-datan-kayttajaksi).

###Embedding it to your webpage
Add the following script tag to the page on which you want to use the plugin:

```html
<script src="http://windmeter.laivuri.net/plugin/windmeter-plugin.js" type="text/javascript"></script>
```

Next, create an HTML element to your page and give it an id. For example:
```html
<div id="windmeter-plugin" class=""></div>
```
You can style the plugin by adding certain classes to the element
```html
<!-- remove plugin border -->
<div id="windmeter-plugin" class="windmeter-plugin-noborder"></div>

<!-- set predetermined plugin size (xs, sm, md, lg or xl) -->
<div id="windmeter-plugin" class="windmeter-plugin-size-md"></div>
```

To get it running, add the following javascript between ```<script></script>``` tags onto your page. Script assumes you are using [jquery](https://jquery.com/).
```javascript
$(document).ready(function(){
    var plugin = windmeter.plugin.createFMIStation({
        elementId: "<insert plugin html element id here>",
        fmiSid: "<insert FMI station id here>",
        fmiApiKey: "<insert your FMI API key here>",
        // location's coordinates to measure the station distance from (optional)
        loc: {
            lat: "<insert location coordinates latitude here>",
            lng: "<insert location coordinates longitude here>"
        },           
        options: {
            // enable/disable extra data (forecast & history) dropdown and controls
            enableExtraData: true,
            // enable/disable station forecast 
            enableForecast: true,
            // enable/disable measurement history
            enableHistory: true								
       }
    });
});
```
List of available FMI station IDs can be found [here](FMI-stations).
