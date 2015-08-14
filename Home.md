# Systeminfo

utility for viewing information about several types of hardware in different output formats

## Features:

- supported hw types:
    * system - summary of info about system
    * pci
    * cpu
    * memory
    * disk
    * tape
    * eth - ethernet devices
    * fcms - fibre channel cards

- supported output formats:
    * summary
    * long
    * detail
    * parsable

## Requirements:

    * python-gudev
    * python-dbus
    * python-dmidecode
    * hwdata
    * python (>=2.6)
