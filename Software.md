# Software

Here is the overview of the Greenhouse system and the GreenhouseLib.

## Overview

The Greenhouse system consists of two applications:

* GreenhouseApp - contains following components:

	* CDP - core components of CDP Framework. No need to modify them.
	
	* GreenhouseController - receives information from sensors and takes required action. 
	
	* SimulationEnvironment - overrides greenhouse sensor values with simulated ones when enabled.
	
	* GPIOServer - is connected to the ventilation and irrigation actuators.
	
	* CDPLogger - stores information about temperature and soil moisture levels.
	
	* TimeProvider - provides either real-time or simulated time to GreenhouseController. 
	
	* I2CIOServer - is connected to the temperature sensors.
	
	* ADS1115IOServer - is connected to the soil moisture sensor.
	
* Gui - contains following views:

	* Main View
	* Temperature View
	* Moisture View
	* Configuration View
	
The GreenhouseApp and its Gui can be run on separate machines. Eg GreenhouseApp can be run on Raspberry PI while its Gui can be run on a Linux/Windows desktop or on another Raspberry Pi. However, both parts must be connected to each other via Ethernet or a wireless network.
	
The GreenhouseLib is custom built library to control and simulate a simple working Greenhouse system. It contains custom built components for the GreenhouseApp to work:

* SimulationEnvironment
* GreenhouseController
* TimeProvider

## Gui

### Main View

The main view consists of two distinguishable parts - custom created Menu and CDPBaseStackedWidget. 

CDPBaseStackedWidget allows to stack multiple widgets. The Buttons (CDPBaseMenuButton) in the Menu are connected to the CDPBaseStackedWidget using the Signals and Slot mechanism where each button sends a different index number to the CDPBaseStackedWidget thus allowing CDPBaseStackedWidget to change views accordingly.

The CDPBaseMeters show different Greenhouse sensor values like inside and outside temperature and soil moisture level. Inside temperature and moisture meter also show a green sector during runtime that represents user configured allowed range for that specific parameter.

The CDPComWidgets are needed to change the mentioned green sector positions in the meters. One CDPComWidget is used to mark the center position of the green sector while the other one is used to mark its range. So there are two CDPComWidgets for each meter. CDPSignals from GreenhouseController are routed to the CDPComWidgets while the widgets themselves are connected to the meters using the Signal and Slot mechanism.

The Night Mode button (CDPBaseToggleButton) is connected to the main window using the Signal and Slot mechanism and is used to switch between night and day mode.

![Main View](https://raw.githubusercontent.com/wiki/CDPTechnologies/Greenhouse/Offline_Main_View.png)

### Temperature View and Moisture View

These views use CDPDatabaseGraphWidget to connect to CDPLogger and plot temperature and moisture values.

The most important properties to configure of the CDPDatabaseGraphWidget are pointed out in the picture below. 

The databaseUrl must be the ip address of the computer, where GreenhouseApp is currently running. The legend and the graph will appear during run time.

The buttons (CDPBaseButton) below are connected to the CDPDatabaseGraphWidget using the Signals and Slot mechanism and are used to control the CDPDatabaseGraphWidget behavior.

![Temperature View](https://raw.githubusercontent.com/wiki/CDPTechnologies/Greenhouse/Config_Database_Graph_Widget.png)

### Configuration View

Configuration view allows to set boundaries to the measured values in the greenhouse and allows to set irrigation times. 

All CDPBaseSliders here are connected to the GreenhouseController component using CDPSignals.

![Configuration View](https://raw.githubusercontent.com/wiki/CDPTechnologies/Greenhouse/Config_View.png)

## Greenhouse App

### Greenhouse Controller

The application is built so that the GreenhouseController listens to I2CIOServer for temperature values, ADS1115IOServer for soil moisture value and TimeProvider for time. The GreenhouseController modifies Ventilating and Irrigating signals, based on the logic inside the GreenhouseLib.  Those signals are in turn, listened by GPIOServer. 

![GreenhouseController Routing](https://raw.githubusercontent.com/wiki/CDPTechnologies/Greenhouse/GreenhouseController_Routing.png)

![GPIOServer Routing](https://raw.githubusercontent.com/wiki/CDPTechnologies/Greenhouse/GPIOServer_Routing.png)

### Simulation Environment

The purpose of the SimulationEnvironment is to provide simulated sensor values and to try out the Greenhouse system whenever the use of sensors and ventilation/irrigation motors is not possible. SimulationEnvironment listens to Irrigation and Ventilation signals from the GreenhouseController and based on its inner logic, produces new output values.

Simulation speed can be changed during run-time by changing SimSpeedMultiplier value.

![Simulation Environment](https://raw.githubusercontent.com/wiki/CDPTechnologies/Greenhouse/SimulationEnvironment_SimSpeed.png)

### Interlock Operator

The Interlock operator has been added inside the CDPSignals that reside inside the I2CIOServer, ADS1115IOServer and TimeProvider. The purpose of the Interlock operator here is to switch between real values coming from hardware and simulated values when SimulationEnvironment is enabled. That way, the Greenhouse system can work in dual mode. For example, the following images show how the interlock operator, that is inside the CurrTime signal inside the TimeProvider component, has been configured.

![Interlock Operator](https://raw.githubusercontent.com/wiki/CDPTechnologies/Greenhouse/TimeProvider_TimeSwitch.png)

* A. This is the value of the interlock operator. If comparator B is true, will have the RoutedValue D, otherwise will have the parent's, that is the CDPSignal, value.
* B. Comparator operator.
* C. Routing for D.
* D. This will become the interlock operator value if the comparison B is true.
* E. Left side value for the Comparator in B.
* F. Routing for G.
* G. Right side value for the Comparator B.
 

![Inside the TimeSwitch](https://raw.githubusercontent.com/wiki/CDPTechnologies/Greenhouse/TimeProvider_TimeSwitch_Interlock.png)


 