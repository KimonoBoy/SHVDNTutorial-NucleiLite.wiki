We have generated some **scripts** using a **Rich Text Editor**. While these **scripts** are operational, they are not ideal since they become increasingly challenging to use as we create more of them. This is where **LemonUI** can be beneficial.

## Introduction to LemonUI
Let me introduce you to **LemonUI**, which is a **framework** or **library** used to design various **UI elements**. These components consist of **menus** and their corresponding **items**. **LemonUI** was created by **Lemon** and is based on **Guad's NativeMenu**. It **simplifies** the process of designing **menus** and gives them a modern appearance as it provides the same **style** that the **GTA V** uses for **menus**.

Below is an example of the **Menu** we'll be creating together  

**Main Menu**  

![image](https://user-images.githubusercontent.com/126190439/227274757-ba55706c-91c0-4924-b10a-3252388e75ec.png)  

**Player Menu**  

![image](https://user-images.githubusercontent.com/126190439/227274857-4125ae87-0777-4ad5-84b9-d693df22db92.png)  

**Vehicle Spawner Menu**  

![image](https://user-images.githubusercontent.com/126190439/227274981-b1e3580e-5e1d-4e9a-bb3b-10c1582caf4b.png)  

**Weapons Menu**  

![image](https://user-images.githubusercontent.com/126190439/227275064-602229dd-8cfe-4b14-9334-8ebccd4e2e4d.png)  

In the full **Nuclei - Mod** we'll elaborate on all the concepts learned so far and **create** a complete **Mod Menu** - each **script** and thought-process will be covered. You can see the full mod at [Nuclei](https://github.com/KimonoBoy/SHVDNTutorial-Nuclei) and its [Nuclei - Wiki](https://github.com/KimonoBoy/SHVDNTutorial-Nuclei/wiki)  

## Creating our Menu using LemonUI
Let's **create** a **menu** that does absolutely nothing, except for **Toggling** **visible** and **not visible**

1. In your **Solution Explorer** - **Delete** the **Class1.cs** file by **Right-Clicking** the file -> **Delete** or **Select** the file and hit **Del**-key  

![image](https://user-images.githubusercontent.com/126190439/227246968-58149872-9a63-489f-88cb-07db6550cfd2.png)  

2. In your **Solution Explorer** - **Right-Click** your **Project** (in my case **NucleiLite**) and **select** **Add** -> **New Item...**

![image](https://user-images.githubusercontent.com/126190439/227247594-dc68cb15-145d-42ca-9ceb-bfa3ad798b8c.png)  

3. In the Window that appears - **Select** the **Class**-item, give it a **name** (in my case **Main.cs**) and click **Add**  

![image](https://user-images.githubusercontent.com/126190439/227248153-3b097405-5a12-454f-93fc-d97dd32cd199.png)

**Note**: _You can name it whatever you like, I like to name my entry points of an application **Main**, hinting that this is the **root**_  

4. You should now see the following  

![image](https://user-images.githubusercontent.com/126190439/227248597-34b49541-73f7-470f-a3d3-85dbfea1a534.png)  

5. **Copy** and **Paste** the below code to your newly created file  

```C#
using System;
using System.Windows.Forms;
using GTA;
using GTA.UI;
using LemonUI;
using LemonUI.Menus;

namespace NucleiLite
{
    public class Main : Script
    {
        ObjectPool menuPool = new ObjectPool();
        NativeMenu mainMenu = new NativeMenu("NucleiLite", "Main Menu");

        public Main()
        {
            // Main Menu
            CreateMainMenu();

            KeyDown += OnKeyDown;
            Tick += OnTick;
        }

        private void CreateMainMenu()
        {
            menuPool.Add(mainMenu);
        }

        private void OnTick(object sender, EventArgs e)
        {
            menuPool.Process();
        }

        private void OnKeyDown(object sender, KeyEventArgs e)
        {
            if (e.KeyCode == Keys.F5)
            {
                mainMenu.Visible = !mainMenu.Visible;
                
            }
        }
    }
}
```  

6. **Build** your **script** (**CTRL + SHIFT + B**)  

**Note**: _If you haven't set up a **Post-Build Event** or followed the [First .DLL Script](https://github.com/KimonoBoy/SHVDNTutorial-NucleiLite/wiki/NucleiLite---Mod-Menu#our-first-dll-compiled-script) on how to **Build** and **Locate** your **script** please do so.  

7. **Reload()** (or hit **Reload**-Key), press **F5** and you should see the following **Menu** appear  

![image](https://user-images.githubusercontent.com/126190439/227376339-816ad3b9-393a-46b2-8122-6e0fe8107f87.png)  


