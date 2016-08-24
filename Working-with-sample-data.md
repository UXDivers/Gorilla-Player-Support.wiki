Sample data can be associated to the XAMLs files using one or a combination of the following mechanisms:

* **SampleData.json**. Provides a way to define the BindingContext of a XAML Page.
* **JsonData** class. Allows to define a custom object structure using JSON directly within you XAMLs files.
Plain objects. Allows to instantiate a custom class form an assembly.

## Using SampleData.json

A **SampleData.json** file can be **defined at the root level of your XAML projects** to control which data must be bound to the BindingContext of each page within the project.

The content of the file must be a JSON object, where each properties defines the sample data of a XAML page.

For example:

Content of **SampleData.json**

~~~
{
    "SampleDataFilePage.xaml" : [
        { "Name": "John", "Age":29, "Photo":"friend_thumbnail_27.jpg" },
        { "Name": "Pam", "Age":32, "Photo":"friend_thumbnail_31.jpg" },
        { "Name": "Casy", "Age":58, "Photo":"friend_thumbnail_93.jpg" },
        { "Name": "Susan", "Age":29, "Photo":"friend_thumbnail_75.jpg" }
    ]
  ...
}
~~~

Content of **SampleDataFilePage.xaml**

~~~
<ContentPage ...>
  <ContentPage.Content>
    <ListView ItemsSource="{Binding .}">
      <ListView.ItemTemplate>
        <DataTemplate>
          <ViewCell>
            ...
            <Label Text="{Binding Name}" VerticalOptions="Center" Grid.Column="1" />
            <Label Text="{Binding Age}" VerticalOptions="Center" Grid.Column="2"/>
            <Image Source="{Binding Photo}" HorizontalOptions="Center" Grid.Column="3"/>
            ...
         </ViewCell>
        </DataTemplate>
      </ListView.ItemTemplate>
    </ListView>
  </ContentPage.Content>
</ContentPage>
~~~

The example defines that the BindingContext of the page **SampleDataFilePage.xaml** must be an array with the data described above.

XAML pages within your project can be identified by specifying:

* the file name (like **SampleDataFilePage.xaml**) or
* the path to the file relative to the project.

For example, consider the following project structure:

~~~
Project
  - SomeFolder
     - A.xaml
  - SomeOtherFolder
     - A.xaml
  - A.xaml
~~~

If you want to provide sample data for the three ```A.xaml``` files at the same time you just write:

~~~
{
	"A.xaml": {}
}
~~~

If you want to target only ```SomeFolder\A.xaml``` you will need to do:

~~~
{
	"SomeFolder\\A.xaml": {}
}
~~~

If you want to target each file separately you will need to do:
~~~
{
	"A.xaml": {},
	"SomeFolder\\A.xaml": {},
	"SomeOtherFolder\\A.xaml": {}
}
~~~

Gorilla will choose the more specific path over the generic one. Therefore although both ```"A.xaml"``` and ```"SomeFolder\\A.xaml"``` will match ```SomeFolder\A.xaml``` the latter will be used.

## Using JsonData class

The JsonData class allows to define a custom data structure using plain JSON. JsonData can be defined within a ResourceDictionary within your XAMLs and later referenced using the StaticResource. 

For example:

~~~
<ContentPage
       ...
       xmlns:common="clr-namespace:UXDivers.Artina.Player;assembly=UXDivers.Artina.Player.Common">
    <ContentPage.Resources>
        <ResourceDictionary>
            <common:JsonData x:Key="People">
                [
                    { "Name": "John", "Age":29, "Photo":"friend_thumbnail_27.jpg" },
                    { "Name": "Pam", "Age":32, "Photo":"friend_thumbnail_31.jpg" },
                    { "Name": "Casy", "Age":58, "Photo":"friend_thumbnail_93.jpg" },
                    { "Name": "Susan", "Age":29, "Photo":"friend_thumbnail_75.jpg" }
                ]
            </common:JsonData>
        </ResourceDictionary>
    </ContentPage.Resources>

    <ContentPage.Content>
            <ListView ItemsSource="{Binding Source={StaticResource People}, Path=Obj}">
                <ListView.ItemTemplate>
                    <DataTemplate>
                        <ViewCell>
                            ...
                                <Label Text="{Binding Name}" VerticalOptions="Center" Grid.Column="1" />
                                <Label Text="{Binding Age}" VerticalOptions="Center" Grid.Column="2"/>
                                <Image Source="{Binding Photo}" HorizontalOptions="Center" Grid.Column="3"/>
                          ...
                        </ViewCell>
                    </DataTemplate>
                </ListView.ItemTemplate>
            </ListView>
    </ContentPage.Content>
</ContentPage>
~~~

In the example the JsonData is used to define a list of people. In the page content that list is bound to a ListView control. The actual object built from the JSON definition is exposed through the Obj property of the JsonData instance. That is why the binding is defined with Path=Obj.

JsonData is defined in Gorilla's common library, therefore you can also use it during your application execution.

## Using Plain Objects

In XAML you can instantiate an object hierarchy and later bind it to your UI.

In the following example an array of strings is instantiated and later bound to a ListView:

~~~
<ContentPage  
       ...
       xmlns:sys="clr-namespace:System;assembly=mscorlib">
    <ContentPage.Resources>
        <ResourceDictionary>
            <x:Array Type="{x:Type sys:String}" x:Key="Data">
                <sys:String>Hello</sys:String>
                <sys:String>World!</sys:String>
            </x:Array>
        </ResourceDictionary>
    </ContentPage.Resources>
    <ContentPage.Content>
        <ListView ItemsSource="{StaticResource Data}">
            <ListView.ItemTemplate>
                <DataTemplate>
                    <ViewCell>
                        <Label Text="{Binding .}"/>
                    </ViewCell>
                </DataTemplate>
            </ListView.ItemTemplate>
        </ListView>
    </ContentPage.Content>
</ContentPage>
~~~

Using a similar approach you can use your own custom made classes. In order to do so you need to:

* define a xml namespace to point where your classes are defined, similar to the xmlns:sys in the example
* define the assembly as a known assembly **(@ToDo: ADD LINK)**
* the assembly must be available at runtime, so you probably will need to use our SDK

[![image](https://cloud.githubusercontent.com/assets/15996999/15627980/0efda4ea-24cb-11e6-8b46-6850e46c877d.png)](https://youtu.be/uL7_Kb4kmVM)