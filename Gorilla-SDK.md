## Gorilla Player SDK usage
For more info please see this [Gorilla SDK question](https://github.com/UXDivers/Gorilla-Player-Support-And-Issues/issues/20).

### Why the SDK ?

Gorilla Player focuses on XAML and in particular Xamarin Forms XAML. This is the only thing he understands, rest everything he cannot understand and will tend to ignore it.

That is what happens with custom renderers. Out of the box, Gorilla cannot parse what is there in your custom renderer and thus will ignore it. In order to fix this and to allow Gorilla to learn new tricks, you will need to instruct him with a few changes that he will need to process the preview.

To allow Gorilla to parse your custom renderers, this is what you need to do:

1. The most important thing to do is to make Gorilla Player part of your application. So far you may have worked with the player as a standalone application to preview your changes, in order for Gorilla to also preview the changes from your custom renderers, it has to be a part of your application. 

2. In order to make Gorilla player part of your application, the very first thing you need to do is to add the player assemblies in your Xamarin.iOS and Xamarin.Android projects. This is explained in detail with an example below. 

3. Based on your scenario, there are 3 different options you can choose from. 

1. Made the functionality available to the player within the device.

    **a)** If the new functionality is a new Control you will need to add the assembly of this new control to the project where the player resides (Xamarin.iOS or Xamarin.Android). 

    **b)** If the functionality is a custom renderer, you will need to add the Gorilla player DLLs to your xamarin.iOS/ Xamarin/Android project. This is depicted below with an example.

    **c)** If the new functionality is some custom Android style sheet defined in the Styles.xml, you will need to define those customizations in the Android project and also make sure the android project has the Gorilla Player DLLs added to it. 

2. Instruct Gorilla that the specific functionality is available. You can do this by using the **Gorilla.json** file. 

Gorilla only understands XAML, therefore for point **a)** above, you may need to instruct Gorilla that a new assembly/namespaces is available and he can use it. You can do this using **Gorilla.json** file. 

Using the **Gorilla.json** file is simple:
* Download the [**Gorilla.json** sample file](https://goo.gl/JI0pYn)
* Add the **Gorilla.json** file to your xamarin forms project 
* Update the **Gorilla.json** file to include all new assemblies that the Gorilla player must know about. 

Below is a sample of the **Gorilla.json** file:

![image](https://cloud.githubusercontent.com/assets/15996999/13547338/c4a8c726-e2ad-11e5-8820-178918c05d87.png)

Note: Once you mark an assembly as known Gorilla will assume that any reference to that assembly within the XAML is OK.
Note: The "types:null" was meant to provide additional information of what is available within the assembly, but currently it is not being used, so ignore it.

For options b) or c) there is nothing to inform to Gorilla Player, only adding the player assemblies in your Xamarin.iOS/ Xamarin.Android projects is sufficient. 
 



##Integrating Gorilla SDK on a project: a real case scenario

In this case we are going to add Gorilla Player as part of our Grial Kit application. SO it can make use of custom controls and custom renderers and preview them on design time. 



### How to preview Grial custom renderers on Gorilla Player

1. Open your Xamarin Studio with Grial solution
2. Make sure you include these SDK references on your project:

![image](https://cloud.githubusercontent.com/assets/15996999/12695776/2d470fb4-c737-11e5-9208-3c5226711896.png)

You will find those DLLs in the Player installation folder where Gorilla Samples, Player and Lib are located –On windows it is generally the following directory:

`C:\Users\<YOURUSERHERE>\Gorilla\Lib`

![image](https://cloud.githubusercontent.com/assets/15996999/12695779/3781aa0c-c737-11e5-9383-6a9bf3200705.png)


Note: Use the common and iOS DLLs in your Xamarin.iOS project


3. Next thing will be to add [**Gorilla.json**](https://goo.gl/JI0pYn) - Download the file from that link and add it to your PCL folder.

![image](https://cloud.githubusercontent.com/assets/15996999/12695781/56d5c9d8-c737-11e5-8a8c-54e08a587fc0.png)


...also you will need the [**SampleData.json**](https://goo.gl/oW7FBK) file used to feed the app UI with data.

4. Now it is time to add some code on MainActivity.cs to allow Gorilla to preview things:


![image](https://cloud.githubusercontent.com/assets/15996999/12695784/67b18cd8-c737-11e5-9e57-6e65a40fdb9d.png)

Simply add this line on Android:

~~~
LoadApplication (UXDivers.Artina.Player.Droid.Player.CreateApplication(ApplicationContext, new UXDivers.Artina.Player.Config("Good Gorilla")));
~~~

...and this line on iOS:

~~~
LoadApplication (UXDivers.Artina.Player.iOS.Player.CreateApplication( new  UXDivers.Artina.Player.Config("Good Gorilla")));
~~~

And comment the default `LoadApplication(new App());` Call. 

5. Next step is to compile and deploy Gorilla Player using latest version you downloaded, to your devices! After that everything should be ready. Simply build and deploy your Xamarin.iOS/ Xamarin.Android project and deploy them on Simulators or devices of your choice. Since the project now contain the Gorilla Player SDK DLLs, you will see the Gorilla Player UI running within your application on simulators. 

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
