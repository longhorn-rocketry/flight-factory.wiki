This page provides a succinct description of the structure of LRA's software platform.

## Components

The platform has two primary components:

* [Photic](https://github.com/longhorn-rocketry/photic) - A library for writing flight computers. Photic contains a hardware abstraction layer used to interface production flight software with simulators.
* [Flight Factory](https://github.com/longhorn-rocketry/flight-factory) - An environment for qualifying aforementioned software in full flight simulations without any hardware whatsoever.

## Relevant Technologies and Languages

* Teensy - A flavor of Arduino microcontroller notable for its compactness and simplicity of multithreading and external storage I/O.
* C/C++ - Languages of choice for all flight software. We prefer these because of their optimality, abundance of low-level features, and ease of compilation for Arduino microcontrollers.
* Python - Easy scripting and data visualization.