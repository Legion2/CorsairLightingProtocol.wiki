As an IDE [Visual Studio](https://visualstudio.microsoft.com/downloads/) with the extension [Visual Micro](https://marketplace.visualstudio.com/items?itemName=VisualMicro.ArduinoIDEforVisualStudio) can be used.
The Visual Micro plugin allows to use `board.txt` files, that overwrites the usb settings when uploading to a board.
So when using Visual Studio you do not have to use the [CLP Boards](https://github.com/Legion2/CorsairLightingProtocolBoards) you can use the normal boards settings for uploading.

When using Visual Studio most steps from the normal setup with Arduino IDE apply.
But the following you have to consider when using Visual Studio as IDE:

- Installing libraries can be done with the integrated [Library-Manager](https://www.visualmicro.com/page/User-Guide.aspx?doc=Library-Manager.html#)
- When compiling with Visual Studio use the "Release" [configuration](https://github.com/MicrosoftDocs/visualstudio-docs/blob/master/docs/debugger/how-to-set-debug-and-release-configurations.md#change-the-build-configuration)
- For debugging don't use the integrated debugger of Visual Studio, as it will most likely break the USB communication.
- Don't forget to include a `board.txt` file in the root directory of your sketch, if you don't use the CLP Boards.

example of a `board.txt` file:
```properties
# build properties for LightingNodePRO

build.vid=0x1b1c
build.pid=0x0c0b
build.usb_product="Lighting Node PRO"
build.usb_manufacturer="Corsair"
```

## Debugging
Use Serial Monitor and upload the sketch with the Debug mode enabled.
To enable the Debug mode, add the following line to the `board.txt`:
```properties
build.extra_flags={build.usb_flags} -DDEBUG
```
If the `board.txt` file already contains `build.extra_flags` add ` -DDEBUG` to the end of the line and remove the `#` at the beginning of the line if there is one.

For advanced debugging you can use the [DebugSketch](https://github.com/Legion2/CorsairLightingProtocol/tree/dev/examples/DebugSketch/DebugSketch.ino).
In the board.txt file, the default values for the debugging options can be set.
After uploading the sketch open the serial monitor with baud rate 115200 and set the line ending to "Line Feed"/"Newline" (`\n`).