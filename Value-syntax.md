To use a property of the payload, prefix the name with a dot (`.`), otherwise, to send a plain string, prefix it with nothing or a colon (`:`). To include a value in your Applet, either type `{{ValueN}}` or click the Add Ingredient button. To send a file, use `@f{relative path to gcode}` or `@-{absolute path}` were the path is in value syntax.

## Examples
 - `.name`: the property `name` of the event payload
 - `:lalala`: the text `lalala`
 - `word`: the text `word`
 - `@f.path`: (for the PrintDone event) a link to the contents of the gcode.
 - `@-.movie`: (for the MovieDone event) a link to the rendered timelapse
 - `@-:/home/pi/test.txt`: a link to the contents of `/home/pi/test.txt`
 - `@-/home/pi/test2.txt`: a link to the contents of `/home/pi/test2.txt`

## Interpretation algorithm

1. If the value begins with a dot (`.`), it will use that prop of the event payload (e.g. `.name` for `PrintDone`)
1. If it begins with an at symbol (`@`):
   1. `path` will be the result of interpreting the string with the first two characters removed as a value
   1. If the second character in the value is an `f` it will prepend to `path` the base uploads folder
   1. Otherwise, the second character should be a dash (`-`)
   1. It will then upload the file at `path` to [file.io](https://file.io) and return a link to that file.
1. If it begins with a colon (`:`) it will use the string after the colon
1. Otherwise, it will just send the plain text
