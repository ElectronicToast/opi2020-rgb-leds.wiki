## Center Column

### Todos
Write a Bash script to flash a hex file to an Arduino **Uno** on Linux.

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

