# Popup
The popup applets are supported by the separate class n19popup that intended to be instantiated only once (singleton). The ProcessNewPopup Siebel function is reimplemented in order to not create the applet in the DOM, but keep creating the PM/PR instances. Even if we skip displaying the modal window, the Siebel limitation that currently could be accessible only one popup is still in place. 

When the instance of the helper class is created for not popup applet, this instance checks if an instance of the n19popup class already exists and creates it if it does not exist yet. Therefore, several instances of the main helper class (n19helper) could exist, but they all operate only with the one instance of the helper popup class (n19popup). 

When an external application ask the Nexus to instantinate () the popup applet 

## Overview
The current solution was tested with pick applets and shuttle applets. The tested functionality:
* Shuttle Applets (as it contains from two applets, the two instances of the helper class are created on instantiating the applet)
  * 
* Pick Applets
  * Navigating and searching in the pick applet
  * Picking a record
  * Data Manipulation Methods are 

Currently, the pure association applet is not tested with the current solution (v.1.0.0). Also, the quite rare situation when the popup applet is opened on the top of another applet 

## Coming refactoring
A new class is going to be created 

## Functions
 