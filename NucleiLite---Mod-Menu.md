We have **developed several functional scripts**. However, it would be **beneficial** to **create** a **user-friendly menu** that could **activate** these **scripts**, **eliminating the need** for the **user** to **recall** each **script's hotkey** and **function**. This **centralization** would **enhance** the **user experience**.

In this section we'll cover the concepts of an **IDE** (**Integrated Development Environment**) and how we can use the **free** and **open-source** **menu**-library, for **ScriptHookVDotNet**, named **LemonUI** to **create** **menus** for our **mod**

## Visual Studio Community Edition

## Download
You can **download** the **free** version of **Visual Studio** - **Visual Studio Community Edition** here [Visual Studio Community](https://visualstudio.microsoft.com/vs/community/)  

**Note**: _Microsoft sometimes changes their **download**-page, if the **link** above is broken, **Google** the follwoing **'Visual Studio Community Download'** and find the correct **download**-url._  

## Installation
1. Run the Visual Studio Installer you've just downloaded.  

2. In the **Available** tab find **Visual Studio Community** and select **Install**.  

![image](https://user-images.githubusercontent.com/126190439/222792495-3b21f627-4d44-48ed-8f03-d9abbe2a8c9e.png)  

3. A new window appears, under the **Workloads** section find **.NET Desktop Development** and select it. You can unselect any of the other **Workloads** if some are selected. Then **Install**  

![image](https://user-images.githubusercontent.com/126190439/222792714-96600286-415e-4887-87c9-de8c1be3bb5f.png)  

4. **IMPORTANT!**: While installing **Visual Studio**, go grab some **coffee** or some snacks.  

Your **Visual Studio Community Edition** should now be installed correctly.  

## Creating a new Project  
In **Visual Studio** we **create** **Projects** rather than singular **.cs** files. These **Projects** contains information about our own **.cs** classes as well as any **Libraries** associated with them (e.g. **ScriptHookVDotNet**, **System.Windows.Forms** and **LemonUI**). Follow the procedure below to **create** a new **Project**  

1. Once installed, open **Visual Studio** and select **Create a new project**  

2. A huge list of different templates to base your project on is now available. To narrow it down select **C#** from the **Languages** dropdown, **Windows** from the **Platforms** dropdown and **Library** from the **Project Types** dropdown(see image in next step, you can also search for the library)  

3. Select the template **Class Library (.NET Framework)** and hit **Next**  

**Note**: _Ensure that you've selected the correct **Class Library** the one with the **.NET Framework** extension!_

![image](https://user-images.githubusercontent.com/126190439/222793366-9543e94c-3ade-493c-9bf0-b6775803dc06.png)  

4. Give the Project a **name**, select a **location**(select a location that is easy for you to find), select the **.NET Framework** that was installed previously in the **Requirements** section (in my case **.NET Framework 4.8**) and hit **Create**  

![Create Project - NucleiLite](https://user-images.githubusercontent.com/126190439/227001603-3a0c911e-b1bd-4416-80ab-128c573291f9.png)  

5. Once created you should be taken to **Class1**  

![image](https://user-images.githubusercontent.com/126190439/227001726-1653da7f-25d2-43a9-afaa-370ceb04170e.png)  

### Adding a Reference (**System.Windows.Forms**)  
1. **Right-Click** **References** in the **Solution Explorer** under your Project (**NucleiLite**)  

![image](https://user-images.githubusercontent.com/126190439/227007616-7229a849-4c1f-4f05-b190-e8bc8705cc16.png)  

**Note**: _If you accidentally closed your **Solution Explorer** you can open it again by going to **View > Solution Explorer**_  
![image](https://user-images.githubusercontent.com/126190439/222803740-186495e1-d9b3-40e4-8b25-be73f6337321.png)  

2. Click **Add Reference...**  

3. Under **Assemblies** click the **Search Bar** and search for **System.Windows.Forms** and check it and hit **OK**  

![image](https://user-images.githubusercontent.com/126190439/222812264-42fdbc16-b406-4326-ac89-a89e534c85db.png)  

You've now successfully added **System.Windows.Forms** to your **References**  

### NuGet - Package Manager
We can absolutely go ahead and download the different libraries required to work with **GTA V** directly from **GitHub** or w/e release page available, but **Visual Studio** has a **built-in** feature called **NuGet - Package Manager** this is an online collection of the latest release **libraries**, so we'll be using this instead, it's much easier to maintain and update. 

#### Integrating ScriptHookVDotNet
1. Select **Tools** -> **NuGet Package Manager** -> **Manage NuGet Packages for Solution...**  

![image](https://user-images.githubusercontent.com/126190439/222800028-537d104c-0b78-4e13-b91d-a7af33e49521.png)  

2. In the **Browse** section, **Search** for **ScriptHookVDotNet** and select **ScriptHookVDotNet3** or whatever version is the latest available to you.  

![image](https://user-images.githubusercontent.com/126190439/222800450-5b3f0fbf-ea38-48a2-a949-f677754ae1ef.png)  

3. A new window will appear to the right, select your projects name, in my case I've called my mod **NucleiLite**, then hit **Install**  

**Note**: _Click **OK** and **Accept** to the pop-up windows about making changes to **Visual Studio** if they appear._  

![image](https://user-images.githubusercontent.com/126190439/227003926-e55356d9-f7c4-444d-9aa7-7ee5afc8aba6.png)  

4. Close the **NuGet - Solution** tab  

![Close NuGet](https://user-images.githubusercontent.com/126190439/222803177-10853858-0a11-482b-aeb7-c910e014e8fa.png)  

5. In your **Solution Explorer** under your **Project** (**NucleiLite** in my case) to the right, click **References** and make sure that **ScriptHookVDotNet3** is now part of your references  

![image](https://user-images.githubusercontent.com/126190439/227004383-d1093eac-b9f7-4bfe-83f6-4b1ee7b82924.png)

**Note**: _If you accidentally closed your **Solution Explorer** you can open it again by going to **View > Solution Explorer**_  

![image](https://user-images.githubusercontent.com/126190439/222803740-186495e1-d9b3-40e4-8b25-be73f6337321.png)  

#### Integrating LemonUI  
Just like we did **ScriptHookVDotNet**, the **LemonUI**-framework is available through **NuGet** as well!  

1. **Open** the **NuGet - Package Manager** again - **Tools** -> **NuGet Package Manager** -> **Manage NuGet Packages for Solution...**

![image](https://user-images.githubusercontent.com/126190439/222800028-537d104c-0b78-4e13-b91d-a7af33e49521.png)  

2. Under the **Browse** tab **Search** for **LemonUI**  

![image](https://user-images.githubusercontent.com/126190439/227005175-0e733d06-4441-4d79-8f41-54148d829f7b.png)  

3. **Select** the **LemonUI.SHVDN3**-package and **Select** your **Project** and hit **Install** to the right  

![image](https://user-images.githubusercontent.com/126190439/227005368-6d2eab14-6ba4-4732-aa7b-aa2fe3c95492.png)  

4. **Ensure** that **LemonUI.SHVDN3** is added to your **References**  

![image](https://user-images.githubusercontent.com/126190439/227005494-e1d76a8c-1e65-4079-bf66-ce43f05a61ba.png)

### Deleting a File from your Project
1. In your **Solution Explorer** - **Delete** the **Class1.cs** file by **Right-Clicking** the file -> **Delete** or **Select** the file and hit **Del**-key  

![image](https://user-images.githubusercontent.com/126190439/227246968-58149872-9a63-489f-88cb-07db6550cfd2.png)  

**Note**: _If you accidentally closed your **Solution Explorer** you can open it again by going to **View > Solution Explorer**_  
![image](https://user-images.githubusercontent.com/126190439/222803740-186495e1-d9b3-40e4-8b25-be73f6337321.png)  

### Adding a new File to your Project
1. In your **Solution Explorer** - **Right-Click** your **Project** (in my case **NucleiLite**) and **select** **Add** -> **New Item...**  

![image](https://user-images.githubusercontent.com/126190439/227247594-dc68cb15-145d-42ca-9ceb-bfa3ad798b8c.png)  

**Note**: _If you accidentally closed your **Solution Explorer** you can open it again by going to **View > Solution Explorer**_  
![image](https://user-images.githubusercontent.com/126190439/222803740-186495e1-d9b3-40e4-8b25-be73f6337321.png)  

2. In the Window that appears - **Select** the **Class**-item, give it a **name** (in my case **Main.cs**) and click **Add**  

![image](https://user-images.githubusercontent.com/126190439/227248153-3b097405-5a12-454f-93fc-d97dd32cd199.png)

**Note**: _You can name it whatever you like, I like to name my entry points of an application **Main**, hinting that this is the **root**_  

3. You should now see the following  

![image](https://user-images.githubusercontent.com/126190439/227248597-34b49541-73f7-470f-a3d3-85dbfea1a534.png)  

## Our First **.dll**-compiled Script  
Let's **create** a simple **compiled** **.dll** **script** that displays the following **Hello Compiled Script** 

1. **Open** your newly created file (in my case **Main.cs**). 

2. **Copy** and **Paste** the following  

```C# 
using System.Windows.Forms;
using GTA;
using GTA.UI;

namespace NucleiLite
{
    public class Main : Script
    {
        public Main()
        {
            KeyDown += OnKeyDown;
        }

        private void OnKeyDown(object sender, KeyEventArgs e)
        {
            if (e.KeyCode == Keys.T) Notification.Show("Hello Compiled Script!");
        }
    }
}
```

### Compiling a Script by Building it
Every time we make changes to our **code** and we want to **update** the **game** with the new **Script**, we'll have to **build** it.

1. Click **Build** -> **Build Solution** (or hit **CTRL + SHIFT + B**)  

![image](https://user-images.githubusercontent.com/126190439/222813312-6f3de668-2f19-4083-b80e-9e3a0210b14c.png)   

### Locating a Compiled Script  
1. Right-Click your **Project (NucleiLite)** -> **Open Folder in File Explorer**  

![image](https://user-images.githubusercontent.com/126190439/227009281-2fa898dc-b764-4912-8184-6b1687311d53.png)  

2. Go to the **bin** -> **debug** and your path should look something like the following:  

**C:\Users\username\Desktop\GTA V Mod Tutorials\NucleiLite\bin\Debug**  

### Testing the Compiled Script
1. **Copy** all the files from the **\bin\Debug**-folder  

2. **Navigate** to your **scripts** folder inside your **Grand Theft Auto V** folder  

**Note**: _if **scripts** does not already exist, create a new folder named **scripts**_

3. **Paste** the **copied** files to your **scripts** folder  

4. **Reload()** the **scripts** through the **Console**_  

**Note**: _You can see how to **Reload()** scripts in this section [Reloading Scripts](https://github.com/KimonoBoy/SHVDNTutorial-NucleiLite/wiki/Creating-our-First-Script#reloading-scripts)  

5. Hit **T** and you should see the following  

![image](https://user-images.githubusercontent.com/126190439/227011074-9f8f12dd-855f-465e-b9b5-a54a347e9475.png)  

## Visual Studio Tips and Tricks
In this section we'll cover a few things in **Visual Studio** that can increase our productivity and make our life much easier.  

### Post-Build Events
Once you've builded your **script** the first time and **copied** all files from your **Debug** folder over to your **scripts** folder, you can set-up something called **Post-Build Events**. **Post-Build Events** are something that happens after a project is successfully compiled - what we'll use this for is to **Copy** our **.dll** file to our **scripts** folder automatically  

**Note**: _Instead of building your **script** and **copying** the files over, you can also download the **LemonUI.SHVDN3.dll** directly and place it in your **scripts** folder manually. You can download it here [LemonUI](https://da.gta5-mods.com/tools/lemonui) or visit the **GitHub** page and download it from here [GitHub - LemonUI](https://github.com/LemonUIbyLemon/LemonUI)_  

1. **Right-Click** your **Project** in **Visual Studio** and select **Properties**  

![image](https://user-images.githubusercontent.com/126190439/227383129-7f209dc2-666c-4d5a-99f6-3f668861ceaa.png)  

2. A new Window appears - **Select** the tab **Build Events** (see image in next step)  

3. In the **Post-Build Events**-section **Paste** in the following  

```
COPY "$(TargetPath)" "C:\Program Files (x86)\Steam\steamapps\common\Grand Theft Auto V\scripts"
```

**Note**: _Change the **path** in the second double-quotes to the **path** of your **scripts** folder_  

![image](https://user-images.githubusercontent.com/126190439/227383462-addf4489-885d-4237-a82f-ee0b58c57de3.png)  

4. **Save** the file (**CTRL + S**)  

Now whenever you successfully **Build** your **Project** a **copy** of the compiled **.dll**-script is automatically **added** to your **scripts** folder.

### Features
Here are some of the cool features of **Visual Studio** - I'll **update** this section from time to time  

### Quick Actions and Refactorings Icon (**light-bulp**)

#### Errors (**red squiggly lines**)
Let's first have a look at how we can fix or correct current issues/errors 

![image](https://user-images.githubusercontent.com/126190439/227602435-346b2616-2d7a-43cb-a995-cfb4c358d597.png)  

Notice the **red squiggly-line** underneath the **CreateMainMenu()** method inside our **constructor**, to fix this issue  

1. **Hover** your mouse over the part of the code where the **red squiggly-line** is - you'll see the following error

```
CS0103	The name 'CreateMainMenu' does not exist in the current context
``` 

2. **Wait** for an **icon** (**light bulb**) to appear 

![image](https://user-images.githubusercontent.com/126190439/227603493-e2d3db04-a143-4a90-b554-1aaf3a5e9ddb.png)  

3. **Click** the **icon** and a new Window appears with ideas for potential fixes  

![image](https://user-images.githubusercontent.com/126190439/227603606-bc757d69-9866-497f-81f9-d4697202deef.png)  

**Note**: _Notice how the suggestion even shows what changes will be made to our code._  

3. In our case, the first **suggestion** seems good enough - **Select** the **Generate method 'CreateMainMenu'**  

![image](https://user-images.githubusercontent.com/126190439/227603991-1d9cd535-b36c-4803-a21a-4b534491ba0c.png)  

Let's try again, this time with **parameters** have a look at the below image  

![image](https://user-images.githubusercontent.com/126190439/227604426-92ad1893-1d9e-4087-9397-bebda55478a6.png)  

1. Once again **Hover** the **red squiggly line** and **click** the **light-bulp icon**  

![image](https://user-images.githubusercontent.com/126190439/227604591-fa476ca2-6ea6-4abb-b3e4-7c7ea4595a15.png)  

2. **Select** the **suggestions**  

![image](https://user-images.githubusercontent.com/126190439/227604829-a6df123e-1e2d-451f-a26f-ac423bc35b81.png)  

**Note**: _You should change the first **parameter** **helloWorld** to something meaningful like **message**_  

Let's try something different

![image](https://user-images.githubusercontent.com/126190439/227605613-e63fa858-df8e-4846-beb3-f51055c71ea0.png)  

Notice the **red squiggly line** beneath the **ObjectPool** - this time instead of **hovering** and **selecting** the **icon** we'll use the **CTRL + .** hotkey. 

1. **Place** your carret at the "word" with the **red squiggly line** underneath  

![image](https://user-images.githubusercontent.com/126190439/227606019-766138ac-7bbf-4056-a34e-f52fa509b0eb.png)  

2. Hit **CTRL + .**  

![image](https://user-images.githubusercontent.com/126190439/227606111-7124914b-ecfe-4982-b830-13a15485faa6.png)  

3. Oh, so we're missing a **using-directive** - hit **Enter**  

![image](https://user-images.githubusercontent.com/126190439/227606283-ca35903f-535a-44e8-8888-9164593a62f2.png)  

Use this feature to your advantage, once you master it, you'll love it!  

### Documentation
When working with **third-party libraries**, sometimes no documentation can be found, but hopefully (and luckily in our case) **LemonUI** and **ScriptHookVDotNet** is decently **documented in code** - we can **decompile** the different **object types** (like **classes**) and view their **content**  

#### Go to Definition
1. Hold down **CTRL** and move your **cursor** over an **object type** and the **content** should now become like a **hyperlink**  

![image](https://user-images.githubusercontent.com/126190439/227654536-91f7fca6-80d0-4ff4-bec2-b9ba0458c055.png)  

2. **Click** the **hyperlink** and you should be taken to a **decompiled** version where you can read the **code**  

![image](https://user-images.githubusercontent.com/126190439/227654819-28c0543f-b920-4400-8132-0a4ff6f7d62b.png)  

Here you can learn about each **object** and their **methods** and **properties**    

#### Object Browser

Some find it easier to view the **libraries** and their behavior in the **Object Browser**-window, the **Object Browser** gives you a full insight in what the **Library** does    

1. In your **Solution Explorer** - **References** -> **Double-Click** **The Library to Inspect**  

![image](https://user-images.githubusercontent.com/126190439/227655302-4bad8dbd-82c3-49ae-b229-47b9bf7d6e4e.png)  

2. An **Object Browser** appears to the left - **Select** the **Library** and then you can **browse** each **object**  

![image](https://user-images.githubusercontent.com/126190439/227655356-b13a92f6-3220-4e3c-83fb-1a7a8367a485.png)  

The **Object Browser** consists of **three Windows**  

**Left Window**  
This is where you **select** the **library** you wish to **browse**, **opening** the **library** gives **access** to the **namespaces** and the **namespaces** defines all of the different **classes/structs/records/enums/interfaces/etc**  

![image](https://user-images.githubusercontent.com/126190439/228076592-48e07477-9732-4068-8772-a02afb068f3c.png)  
 
**Upper Right Window**  
When you've selected an **object** in the **library window** to the **left**, all of its related **methods/properties/events/etc** becomes available in the **Upper Right Window**  

![image](https://user-images.githubusercontent.com/126190439/228076830-189f31c5-d88c-45f4-94bc-dfc0f5540e97.png)  

**Bottom Right Window**  
Select any of the **members** inside the **Upper Right Window** and it's **full documentation** for that **specific member** becomes available in the **Bottom Right Window**  

![image](https://user-images.githubusercontent.com/126190439/228077065-bb4e4a42-c240-40a6-ad5d-d5203220bf05.png)  

### IntelliCode
IntelliSense suggests members and methods of a particular class or object as you type, along with their parameters and brief descriptions. This can help you write code faster and reduce errors by preventing you from having to remember exact syntax or spelling.

To access IntelliSense in Visual Studio, you can start typing a method name or object and a list of possible members or methods will be displayed in a dropdown list. You can then select the desired member or method from the list, and Visual Studio will automatically complete the code for you, including any required parameters.

IntelliSense is a powerful tool for developers that can save a lot of time and help ensure that code is written correctly.

See the **Examples** below  

#### Code Completion
In the below **image** i've added three **menus** to our **menuPool** as I enter a new line, **Visual Studio** knows that I have four **menus** and since I've added the other three it automatically suggests to add the fourth  

![image](https://user-images.githubusercontent.com/126190439/227727259-71165c7f-0da1-4b49-8bad-d6330c77406d.png)  

Use the **Tab** on your **KeyBoard** to insert the entire line of code.  

#### Code Suggestions
As you begin to **type** in **Visual Studio**, the **IDE** will pop-up a small **menu** with available **methods, classes, w/e** you might need see the example below  

![image](https://user-images.githubusercontent.com/126190439/227727369-af94c7be-dbad-472e-b63d-5fa9d2df51ed.png)  

Here you can see all the valid **methods** associated with that **object** - in this case all the valid **methods, properties, events, etc** associated with the **ObjectPool** class  

You can **specify** what type you're looking for, e.g. does the **lightning-bolt** represent **events** - if you select it, all the valid **events** of that **object** is displayed  

![image](https://user-images.githubusercontent.com/126190439/227727467-f2474cbc-9cc9-41b8-bfe2-531638dc706e.png)  

You can also see information about each subject - what it returns, what parameter it expects, what it does, etc  

![image](https://user-images.githubusercontent.com/126190439/227727567-e59fdc94-0aaf-4aba-86a2-1656b25241b9.png)  

By clicking the **up** and **down** arrow you can specify which **overloaded** **method** you wish to use  

![image](https://user-images.githubusercontent.com/126190439/227727655-1d0d5d51-b7e0-4d1f-a37d-e0a47428f427.png)  

![image](https://user-images.githubusercontent.com/126190439/227727674-6dc0faa7-6754-4175-9907-ea074a636583.png)  

**Note**: _You don't have to specify which **constructor** you're using, **C#** will look for the **constructor** where your **input** matches its specification. So if you're typing ```new NativeItem("Hello World", "A Hello World Item");``` the compiler automatically knows that you're refering to the **constructor** that takes two **arguments** / **parameters** / **inputs**_  

You'll even see what **parameter** (**input**) you're currently working on  

![image](https://user-images.githubusercontent.com/126190439/227727723-a4f07110-91c8-4c5e-b9aa-8ec1e44b1f41.png)  

If you're using something that does not have a **Documentation**-implementation, you can still get a hint from the **parameter** as to what input is expected  

![image](https://user-images.githubusercontent.com/126190439/227727812-4e613708-e668-49ca-8ba2-9d143ba4d9d8.png)  

The above takes a **string message**, a **float posX** and **float posY**, probably indicating **where** on the **screen** to **display** this **message**.  

[Previous - Give All Weapons Script](https://github.com/KimonoBoy/SHVDNTutorial-NucleiLite/wiki/Give-all-Weapons-Script)  
[Next - Introduction to LemonUI](https://github.com/KimonoBoy/SHVDNTutorial-NucleiLite/wiki/Developing-our-Mod-Menu)  
