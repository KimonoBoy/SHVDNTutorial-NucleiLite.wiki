We have developed several functional **scripts**. However, it would be beneficial to create a user-friendly **menu** that could activate these **scripts**, eliminating the need for the **user** to recall each script's **hotkey** and **function**. This centralization would enhance the **user** experience.

In this section we'll cover the concepts of an **IDE** (**Integrated Development Environment**) and how we can use the **free** and **open-source** **menu**-library, for **ScriptHookVDotNet**, named **LemonUI** to **create** **menus** for our **mod**

## Visual Studio Community Edition

### Download
You can **download** the **free** version of **Visual Studio** - **Visual Studio Community Edition** here [Visual Studio Community](https://visualstudio.microsoft.com/vs/community/)  

**Note**: _Microsoft sometimes changes their **download**-page, if the **link** above is broken, **Google** the follwoing **'Visual Studio Community Download'** and find the correct **download**-url._  

### Installation
1. Run the Visual Studio Installer you've just downloaded.  

2. In the **Available** tab find **Visual Studio Community** and select **Install**.  

![image](https://user-images.githubusercontent.com/126190439/222792495-3b21f627-4d44-48ed-8f03-d9abbe2a8c9e.png)  

3. A new window appears, under the **Workloads** section find **.NET Desktop Development** and select it. You can unselect any of the other **Workloads** if some are selected. Then **Install**  

![image](https://user-images.githubusercontent.com/126190439/222792714-96600286-415e-4887-87c9-de8c1be3bb5f.png)  

4. **IMPORTANT!**: While installing **Visual Studio**, go grab some **coffee** or some snacks.  

Your **Visual Studio Community Edition** should now be installed correctly.  

### Creating a new Project  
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
1. **Right-Click** **References** in the **Solution Explorer** under your Project (Nuclei)  

![image](https://user-images.githubusercontent.com/126190439/222812398-4be7762f-4a50-45e8-92e9-d2f3a6a16b38.png)  

**Note**: _If you accidentally closed your **Solution Explorer** you can open it again by going to **View > Solution Exploderer**_  
![image](https://user-images.githubusercontent.com/126190439/222803740-186495e1-d9b3-40e4-8b25-be73f6337321.png)  

2. Click **Add Reference...**  

8. Under **Assemblies** click the **Search Bar** and search for **System.Windows.Forms** and check it and hit **OK**  

![image](https://user-images.githubusercontent.com/126190439/222812264-42fdbc16-b406-4326-ac89-a89e534c85db.png)  

Congratulations, you've now successfully setup **Visual Studio** to work with **ScriptHookVDotNet**, now the most tedious part is over and you're ready to develop your first mod.  

### NuGet - Package Manager

#### Integrating ScriptHookVDotNet

#### Integrating LemonUI

### Our First **.dll**-compiled Script  

## Introducing LemonUI

### Creating our First LemonUI Menu