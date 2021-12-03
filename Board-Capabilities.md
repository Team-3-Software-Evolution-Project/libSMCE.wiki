This page contains information and notes on the Capabilities currently available on the SMCE board.
## Attachments
* [OmniVision](#OmniVision)
* [Ethernet](#Ethernet)
* [Uart](#Uart)
* [MQTT](#MQTT)
* [Print](#Print)
* [SD](#sdcard-v13)

### OmniVision
Class: `OV767X`  
Notes:
* SMCE support the use of OV767X OmniVision camera feed. 
* Use `OV767X::begin(resolution, format, fps)` and `OV767X::end()` to start and end the camera feed. 
* Use `OV767X::width()` and `OV767X::height()` to get the width and height of the camera feed. 
* Use `V767X::bitsPerPixel()` and `OV767X::bytesPerPixel()` to get expected bit and byte rates. 
* ´OV767X::readFrame(buffer)´ is used to read.....
* `OV767X::horizontalFlip()`, `OV767X::noHorizontalFlip()`, `OV767X::verticalFlip()` and `OV767X::noVerticalFlip()` are used to change the orientation of the image. 

### Ethernet
Classes: -
Notes:
* 

### Uart
Struct: `HardwareSerial : Stream`  
Notes:  
* The SMCE board has support for uart channel streaming. 

### MQTT
Class: `MQTTClient`
Notes:  
* Apart from Uart the SMCE board also supports the MQTT communication protocol. 
* 

### Print
Class: `Print`  
Notes:  
* Print provides human-readable ASCII printouts. 
* Might be used with liquid crystal display for simple printouts. 
* 

### SDCard (>=v1.3)

