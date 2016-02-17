## Gorilla Player SDK usage
For more info please see this [Gorilla SDK question](https://github.com/UXDivers/Gorilla-Player-Support-And-Issues/issues/20).

### Why the SDK ?

Gorilla Player focuses on XAML and in particular Xamarin Forms XAML.
This is the only thing he understands, everything else he cannot understands will be ignored by him.

That is what happens with custom renderers. 
So in order to allow Gorilla to learn new tricks, you will need to instruct him which things will be needed to process the preview. 

For such endeavor you need to:

1. Made the functionality available to the player within the device.

    **a)** if the new functionality is a new Control you will need to add the assembly to the project where the player resides and make sure it is available on runtime.

    **b)** If the new functionality is a custom renderer, made the assembly available and instruct Xamarin Forms to use it, from the project where the player resides.

    **c)** if the new functionality is some custom Android style sheet defined in the Styles.xml, you will need to define those customizations in the Android project where the player resides, so they are available on it.

2. Instruct Gorilla that the specific functionality is available. 

Gorilla only understands XAML, therefore only in **a)** you may need to instruct Gorilla that a new assembly/namespaces is available and he can use it. 

For **b)** or **c)** there is nothing to inform. Gorilla.json is the current way to instruct Gorilla that an assembly is available. Once you mark an assembly as known Gorilla will assume that any reference to that assembly within the XAML is OK.

The `"types:null"` was meant to provide additional information of what is available within the assembly, but currently it is not being used, so ignore it.


##Integrating Gorilla SDK on a project: a real case scenario

In this case we are going to paste the procedure to add the SDK to Grial UI Kit so it could be a reference for other projects.



### How to preview Grial custom renderers on Gorilla Player

1. Open your Xamarin Studio with Grial solution
2. Make sure you include these SDK references on your project:

![image](https://cloud.githubusercontent.com/assets/15996999/12695776/2d470fb4-c737-11e5-9208-3c5226711896.png)

You will find those dll from the Player installation folder where Gorilla Samples, Player and Lib are located -Windows sample here-:

`C:\Users\<YOURUSERHERE>\Gorilla\Lib`

![image](https://cloud.githubusercontent.com/assets/15996999/12695779/3781aa0c-c737-11e5-9383-6a9bf3200705.png)



3. Next thing will be to add [**Gorilla.json**](https://goo.gl/JI0pYn) - Download the file from that link and add it to your PCL folder.

![image](https://cloud.githubusercontent.com/assets/15996999/12695781/56d5c9d8-c737-11e5-8a8c-54e08a587fc0.png)


...also you will need the [**SampleData.json**](https://goo.gl/oW7FBK) file used to feed the app UI with data.

4. Now it is time to add some code on MainActivity.cs to allow Gorilla to preview things:


![image](https://cloud.githubusercontent.com/assets/15996999/12695784/67b18cd8-c737-11e5-9e57-6e65a40fdb9d.png)

Simply add this line:

~~~
LoadApplication (Player.Droid.Player.CreateApplication(ApplicationContext, new Player.Config("Good Gorilla")));
~~~


5. Remember to compile and deploy Gorilla Player using latest version you downloaded on your devices! After that everything should be ready.

6. Now everything should be in place so next thing to do is just to Run Grial...then you will see Gorilla Player, make sure to select Gorilla server:

![image](https://cloud.githubusercontent.com/assets/15996999/12695789/7475c402-c737-11e5-8b78-20ec3a8aeee4.png)
![image](https://cloud.githubusercontent.com/assets/15996999/12695793/82080a1c-c737-11e5-8bce-d24d673ff2d3.png)
![image](https://cloud.githubusercontent.com/assets/15996999/12695795/8d6cd96e-c737-11e5-9a5d-b72421ef6f34.png)

7. Then simply start by choosing your XAML file:

![image](https://cloud.githubusercontent.com/assets/15996999/12695799/96a94904-c737-11e5-8181-d07e18053a96.png)