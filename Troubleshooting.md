# I can't upload a new Sketch to my SparkFun Pro Micro

1. [read on how to reset to Bootloader](https://learn.sparkfun.com/tutorials/pro-micro--fio-v3-hookup-guide/troubleshooting-and-faq#ts-reset)
1. Reset the Pro Micro to bootloader
1. While the Pro Micro is in the bootloader, set the Serial Port to the COM port of the bootloader.
1. Wait eight seconds so Pro Micro is in user mode again
1. Upload your sketch
1. While the upload is in progress, reset the Pro Micro to bootloader
1. If the upload fails, retry the last two steps, the timing is very important

# I get the error `'CorsairLightingProtocolHID' does not name a type; did you mean 'CorsairLightingProtocolSerial'?`

Look at step 2 of the [Getting Started](https://github.com/Legion2/CorsairLightingProtocol#create-a-lighting-node-pro), and make sure you have selected a CLP Board before compiling.