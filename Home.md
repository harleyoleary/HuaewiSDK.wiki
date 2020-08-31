# Huaewi SDK Troubleshooting and Wiki

* Error: Cannot Establish Connection with Server/Host
* Fix: Update Intel/Realtek WiFi or Ethernet Drivers then Restart Computer.
------------------------------------------------------------------------------
* Error: Unable to Find USBMUXD SF1
* Fix: Download SF1 USBMUXD from www.usbmuxd.com/downloads/SF1USB then place USBMUXD.fcp into the SDK Directory
------------------------------------------------------------------------------
* Error: Process Cannot Be Complete [ -81,-93,-15 ]
* Fix: Press Windows+R and type services then search for WinSDKService then kill the service.
------------------------------------------------------------------------------
* Error: Device Found :: Failed to Connect to Device :: Reconnecting .......
* Fix: On Your WiFiLink Circut DE-SOLDER C1,F1,B6 MiniCable.
* Reason: C1,F1,B6 Solder will loop circut to prevent the device from connecting.
------------------------------------------------------------------------------
* Error: Failed to Upload Data [ -30,-20,-90 ]
* Fix: On Your WiFiLink Ciruct DE-SOLDER L2,B8,N4
* Reason: L2,B8,N4 is a security feature to prevent data uploading, desoldering will remove that feature.
------------------------------------------------------------------------------

# How to Install XMEX Bootloader on WiFi Circut

1. Start by Desoldering F1,B6,L2,B8,N4,C1,F1,B6 while device is disconnected.
2. Reboot your WiFiLink Circut in Data Restore Mode by Soldering RSM Tag While on Awaiting Connection Screen.
3. Proceed to Connect WiFiLink to Computer and Upload XMEX Resource Files from XMEX.COM/RESOURCES/WiFiCircut/pzz1.rar
4. Once Finished you will be displayed a still blank blue screen.
5. Solder F1,C1,B6 it should then reboot and show the message "CONNECT XMEX MODULE"
6. Solder your XMEX Positive ( + ) pin to F1 and Solder your XMEX Negative ( - ) pin to C1.
7. Device should Turn Off and Back On with Awaiting XMEX Key.
8. Finally Solder your XMEX SCM KEY Pin to B6 while holding down reset key.
9. Once Finished it should install all XMEX Updates.
10. Enjoy your XMEX Module.
