## Gorilla Player SDK usage

### Why the SDK ?

Gorilla Player focuses on XAML and in particular Xamarin Forms XAML. This is the only thing he understands, rest everything he cannot understand and will tend to ignore it.

That is what happens with custom renderers. Out of the box, Gorilla cannot parse what is there in your custom renderer and thus will ignore it. The same would happen with any other non-XAML artifact like custom controls, converters, static references, styles defined through platform specific means, etc. In order to fix this and to allow Gorilla to learn new tricks, you will need to instruct him with a few changes that he will need to process the preview.

There are two different ways of doing this:

1. Integrate Gorilla Player SDK to your application. This is usually the most common approach. It is the best approach when you want previewer very specific for your application needs, that knows all your custom stuff including assemblies, resources, platform specific styes. 
2. Extend the Gorilla Player solution (installed as part of Gorilla installation) by adding assemblies/fonts/resources you need there. For example, if in your apps you usually use [XLabs](https://github.com/XLabs/Xamarin-Forms-Labs) controls and [Prism](https://github.com/PrismLibrary/Prism), you might create a version of the Gorilla Player app which is capable of previewing standard XAML + XLabs controls + Prism. 

For the former approach you need to:
* Add [Gorilla Player SDK nuget](https://www.nuget.org/packages/UXDivers.GorillaPlayer.SDK/) packages to  Xamarin.iOS and Xamarin.Android projects. Packages should be added only to those projects that acts as entry points to your application (i.e. where the `LoadApplication` is performed). 
* Instruct Gorilla to instantiate the application for you.
* Register the new known assemblies in the configuration object (i.e. `Config`, see bellow) and enable their usage in XAML files through the `Gorilla.json`.

For the latter approach you need to:
* Add the assemblies/resources you need to the player projects (Android and iOS)
* Register the new known assemblies in the `Config` object.
* On each previewed project, you need to enable referencing those new assemblies from the XAML files by declaring them in the `Gorilla.json`.

What follows is an example of how to integrate Gorilla to an existent application.



##Integrating Gorilla SDK on a project: a real case scenario

In this case we are going to add Gorilla Player as part of our [Grial UI.Kit](http://grialkit.com/) application. So it can make use of custom controls and custom renderers and preview them on design time. 



### How to preview Grial custom renderers on Gorilla Player

1. Open your Xamarin Studio with Grial solution
2. Add [Gorilla Player SDK nuget](https://www.nuget.org/packages/UXDivers.GorillaPlayer.SDK/) packages to platform specific projects that act as the entry points to your application (i.e. Grial.iOS and Grial.Droid).
3. Next thing will be to add [`Gorilla.json`](https://goo.gl/BQ2jIn) at the root of the PCL project (Build action should be `None`). The file essentially states that all XAML references to elements within the assembly `UXDivers.Artina.Shared` should be considered valid. 

![image](https://cloud.githubusercontent.com/assets/15996999/12695781/56d5c9d8-c737-11e5-8a8c-54e08a587fc0.png)

...also you will need the [**SampleData.json**](https://goo.gl/4MOi3V) file that contains the design time sample data for Grial.

4. Now it is time to add some code on `MainActivity.cs` (and `AppDelegate.cs`) to launch your application in Gorilla mode and start previewing things:

![image](https://cloud.githubusercontent.com/assets/16000584/16170660/452a8634-3531-11e6-80f4-906fdd00612b.png)

Simply comment the default `LoadApplication(new App());` call and add this line to Android:

~~~
LoadApplication (UXDivers.Gorilla.Droid.Player.CreateApplication(
    ApplicationContext, 
    new UXDivers.Gorilla.Config("Good Gorilla").RegisterAssemblyFromType<UXDivers.Artina.Shared.CircleImage>()));
~~~

...and this line on iOS `AppDelegate.cs`:

~~~
LoadApplication (UXDivers.Gorilla.iOS.Player.CreateApplication( 
  new  UXDivers.Gorilla.Config("Good Gorilla").RegisterAssemblyFromType<UXDivers.Artina.Shared.CircleImage>()));
~~~

These lines do the following things:
* ask Gorilla to instantiate the application for you
* configure Gorilla SDK through the `Config` object, saying your server is called `Good Gorilla`
* register the `UXDivers.Artina.Shared` assembly as a known assembly to the SDK

Currently, Gorilla requires a double registration of all new assemblies (i.e. in `Gorilla.json` and in `Config` object). That is something we will simplify in future releases. 

New assemblies can be registered in the `Config` object using:
* the `RegisterAssembly` or `RegisterAssemblies` method which receive an `Assembly` / `Assembly[]` respectively;
* the `RegisterAssemblyFromType` or `RegisterAssembliesFromTypes` methods that receives as generic argument(s) a random type within the assembly(ies) you want to register.

Note: `RegisterAssemblyFromType<UXDivers.Artina.Shared.CircleImage>()` is just a convenient way to say `RegisterAssembly(typeof(UXDivers.Artina.Shared.CircleImage).GetTypeInfo().Assembly)`

5. Next step is to compile and deploy Gorilla Player to your devices! After that everything should be ready. Simply build and deploy your Xamarin.iOS/ Xamarin.Android project and deploy them on Simulators or devices of your choice. Since the project now contain the Gorilla Player SDK, you will see the Gorilla Player UI running within your application on simulators. 

6. Now everything should be in place so next thing to do is just to Run Grial Project, then you will see Gorilla Player, make sure to select Gorilla server:

![image](https://cloud.githubusercontent.com/assets/15996999/12695789/7475c402-c737-11e5-8b78-20ec3a8aeee4.png)
![image](https://cloud.githubusercontent.com/assets/15996999/12695793/82080a1c-c737-11e5-8bce-d24d673ff2d3.png)
![image](https://cloud.githubusercontent.com/assets/15996999/12695795/8d6cd96e-c737-11e5-9a5d-b72421ef6f34.png)

7. Then simply start by choosing your XAML file:

![image](https://cloud.githubusercontent.com/assets/15996999/12695799/96a94904-c737-11e5-8181-d07e18053a96.png)


### Things to keep in mind

* Gorilla Player app must be running on your machine. You can validate this by verifying that you can see the gorilla icon in your system tray.

![image](https://cloud.githubusercontent.com/assets/15996999/13547392/d17df672-e2af-11e5-920f-06cb9919bc2e.png)

* Make sure your Gorilla Player is connected to the same Gorilla Server as seen in the system tray. 
* Ensure that your IDE is in connected state. If you are using Visual Studio you can check this from Gorilla Player Status Window. You can open this window from View/Other Windows/ Gorilla Player Status 
Click on Connect if not already in connected state:

![image](https://cloud.githubusercontent.com/assets/15996999/13547395/005302e4-e2b0-11e5-813b-df8ab00f5edc.png)

![image](https://cloud.githubusercontent.com/assets/15996999/13547405/21d1f54c-e2b0-11e5-84b6-098ce5319bce.png)

That's all you are good to go. Fire up your app on simulator, it will show the Gorilla Player UI, connect to gorilla server and edit your XAML in your favourite IDE. Notice how Gorilla can now also preview your custom controls and custom renderer changes too. 


For more info please see this [Gorilla SDK question](https://github.com/UXDivers/Gorilla-Player-Support-And-Issues/issues/20).
