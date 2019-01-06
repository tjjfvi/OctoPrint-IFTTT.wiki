**NOTE: All of these require OctoPrint to be accessible externally!**

All URLs must be prefixed with `[[IP]]:[[PORT]]` and postfixed with `?apikey=[[APIKEY]]`.<br>
The content-type is always JSON.<br>
The method is always POST unless otherwise specified.

**Preheat nozzle:**<br>
URL: `/api/printer/tool`<br>
Body: `{"command":"target","targets":{"tool0":[[TEMP]]}}`

**Preheat bed:**<br>
URL: `/api/printer/bed`<br>
Body: `{"command":"target","target":[[TEMP]]}`

**Trigger OctoPrint system action:**<br>
URL: `/api/system/commands/[[SOURCE]]/[[ACTION]]`<br>
Body: (none)

More can be found in the [OctoPrint docs](http://docs.octoprint.org/en/master/api/index.html).