## Center Column

### Todos
* Write a Bash script to flash a hex file to an Arduino **Uno** on Linux.
* Figure out if the `.standard.hex` file produced by "Export Compiled Binary" in Arduino works, or if should use the binary in `C:\Users\THE_USER\AppData\Local\Temp\arduino_build_NUMBER/FILENAME.hex`.

### Dependencies
* [Heimdall](https://github.com/ElectronicToast/heimdall) hardware abstraction library for Bifröst
* OPI2020CenterColumn library
* FastLED
* ArduinoFHT

### Workflow
* Copy the Heimdall and OPI2020CenterColumn libraries to your Arduino library directory
* Write code
* Compile for Arduino **Uno** and export the compiled binary `.hex` to `center-console/bin/`
* Commit and push
* Pull binary on remote server
* Flash using script

