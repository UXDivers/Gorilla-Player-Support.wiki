Before you can preview anything you need to install Gorilla Player in each of the devices you want to preview with. Those can be real devices or emulators. For real devices, there are two ways of installing Gorilla, you can install it directly from the Apple Store or Google Play or you can deploy it yourself. In the case of the emulators, since the application stores are not available, you need to manually deploy Gorilla to them.

## Installing Gorilla from the Application Store

To install Gorilla Player on real devices simply scan the QR codes below:

![image](https://cloud.githubusercontent.com/assets/16000584/19961833/7d9796be-a193-11e6-9019-c5df43e6d4e5.png)

Or use the following links:
* Apple Store: [https://goo.gl/G72G9p](https://goo.gl/G72G9p)
* Google Play: [https://goo.gl/6Bbbtv](https://goo.gl/6Bbbtv)

## Building and Deploying Gorilla yourself

Using Visual Studio or Xamarin Studio, open the Gorilla Player solution located in the Player and Samples location. You can right click the system tray/menu bar icon and select the "Show Player and Sample location" option, which will open the folder in the explorer/finder. 

![image](https://cloud.githubusercontent.com/assets/16000584/19961846/95a79722-a193-11e6-98da-273f60cd582e.png)

Once the solution is open, set as startup project the ***Player.Droid*** or ***Player.iOS*** projects, depending on the platform you want to target. Then select the device you want to deploy to, e.g. simulator or real device connected to your machine. And finally just hit play. The player should be build and deployed to the device. The application will look as follows:

![image](https://cloud.githubusercontent.com/assets/15996999/15378067/9a9494c4-1d36-11e6-8b33-7f2774837ec4.png)

> **Note**: By default Gorilla will try to discover the server installed in your desktop machine and establish a connection automatically. In case that doesn't happen you might need need to attempt a manual connection, by entering enter server's IP and the port being listened. Please review the [Troubleshooting Connectivity](https://github.com/UXDivers/Gorilla-Player-Support/wiki/Troubleshoouting-Connectivity) document.

Once the connection is established you will have everything needed to preview on that device. Repeat the process for every device you will be using for your app development and testing.


For more information please check the following video:


https://youtu.be/2smWmaWaiPA