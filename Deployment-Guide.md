# Deployment Guide for PikachuDrinkingWindex

[Flora's Example](https://docs.google.com/presentation/d/1-afmt3XGlzlVqjwS8Ign6y61j-st1VhoFk3uwW3o6Sk/edit#slide=id.gfb5acf7e8b_0_0)

## Purpose
- move a website from a local environment to live servers
- make website accessible to others
- not just local system

## Set up
- Raspberry Pi (Raspberry Pi 400 Unit Keyboard)
- VNC Viewer (on both Pi and on host)
- Monitor
- Keyboard & Mouse

## Raspberry Pi
1. connect power source
2. connect mouse through USB port
3. connect to monitor to view through an HDMI cable
4. power up the pi, login and get setup

## VNC Viewer
1. create account on personal computer
2. download VNC Viewer on personal computer and on the Raspberry Pi
3. in VNC Viewer application, select "computers" from the sidebar and then select the raspberry pi computer (Name: ...)

## set up Java Web on Raspberry Pi
### In terminal...
1. install necessary packages\
`sudo apt install & sudo upgrade`\
`sudo apt install default-jre default-jdk maven`
2. clone the repository\
`cd` for navigating files and `cd~` to navigate to home directory\
`git clone https://github.com/florayuan18/pikachudrinkingwindex.git`
3. run the repository\
`cd pikachudrinkingwindex`\
`sudo mvn spring-boot:run`
4. test site on raspberry pi browser (Chromium) using "localhost:8080"

## setting up a Java web application on Raspberry Pi
1. ...