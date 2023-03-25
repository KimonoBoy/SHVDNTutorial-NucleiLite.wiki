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
            menuPool.Add(mainMenu);

            KeyDown += OnKeyDown;
            Tick += OnTick;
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

**Note**: _If you haven't set up a **[Post-Build Event](https://github.com/KimonoBoy/SHVDNTutorial-NucleiLite/wiki/NucleiLite---Mod-Menu#post-build-events)** or followed the [First .DLL Script](https://github.com/KimonoBoy/SHVDNTutorial-NucleiLite/wiki/NucleiLite---Mod-Menu#our-first-dll-compiled-script) on how to **Build** and **Locate** your **script** please do so._  

7. **Reload()** in the **Console** (or hit **Reload**-Key), press **F5** and you should see the following **Menu** appear  

![image](https://user-images.githubusercontent.com/126190439/227376339-816ad3b9-393a-46b2-8122-6e0fe8107f87.png)  

### Code Breakdown - Simplified
Just like we did our single **scripts** from previously, let's break this down  

```C#
using LemonUI;
using LemonUI.Menus;
```

We've added two new **using**-statements, these are a part of the new **library** we've implemented (**LemonUI**). This **Library** is used for creating **UI Elements** in our case **Menus**  

```C#
namespace NucleiLite
```

A **namespace** can be considered a way to group files together - **LemonUI** is a **namespace**, **LemonUI.Menus** is another **namespace**, so if we were to use our **NucleiLite** and its functionality in another project, we would reference the **namespace**  

```C#
ObjectPool menuPool = new ObjectPool();
```

An **ObjectPool** is used to **store** and **manage** a "collection" of **objects** in our case a "collection" of **Menus**  

```C#
NativeMenu mainMenu = new NativeMenu("NucleiLite", "Main Menu");
```

The **LemonUI** and its associated libraries provides us with a bunch of different **UI Elements**, **NativeMenu** is one of those **elements** and is the **Menu** itself - we can define as many **menus** as we like, and later we'll be adding **SubMenus** to our **Menus**  

```C#
        public Main()
        {
            menuPool.Add(mainMenu);

            KeyDown += OnKeyDown;
            Tick += OnTick;
        }
```

We're interrested in the following  

```C#
menuPool.Add(mainMenu);
```

Remember how our **ObjectPool** named **menuPool** is like our "collection" of **menus** - this call **adds** our **mainMenu** item to that "collection"  

```C#
        private void OnTick(object sender, EventArgs e)
        {
            menuPool.Process();
        }
```  

In order for our **menu** to be updated and represented properly, we **Process** all of our **objects** inside our **ObjectPool** every frame  

```C#
        private void OnKeyDown(object sender, KeyEventArgs e)
        {
            if (e.KeyCode == Keys.F5)
            {
                mainMenu.Visible = !mainMenu.Visible;
            }
        }
```

The **F5**-key **Toggles** our **mainMenu** **on** and **off**  

### Code Breakdown - Advanced
Let's understand what's going on here  

```C#
using LemonUI;
using LemonUI.Menus;
```  

```C#
namespace NucleiLite
```

In C#, a namespace is a way to organize related code elements and to prevent naming conflicts. The namespace statement declares a scope that contains a set of related C# objects. In this code, the namespace statement is used to group all the classes, methods, and properties within a single namespace named "NucleiLite".

The namespace declaration at the top of the code tells the C# compiler that all the classes and methods within the code belong to the NucleiLite namespace. This is done to ensure that any class or method defined within the namespace is unique and does not conflict with other namespaces or objects defined elsewhere in the program.

Using namespaces also allows developers to organize their code in a more logical and structured way, making it easier to find and understand the different parts of the program.

These **using-directives** allows us to work with the **LemonUI**-framework. 

You can learn more about [namespaces](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/namespaces) and [using directives](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/using-directive)  

```C#
ObjectPool menuPool = new ObjectPool();
```  

The ObjectPool class is used to manage the NativeMenu object that is created later in the code. The ObjectPool is a container that holds references to one or more objects that can be added to or removed from the pool as needed. The pool is used to efficiently manage the memory used by the objects and to provide a central location for accessing and manipulating them.  

This above code creates a new instance of the ObjectPool class named "menuPool". Once the ObjectPool is initialized, it can be used to manage any number of objects, including the NativeMenu that is created later in the code.

You can learn more about instantiation (**Creating new**) at [Instance Constructors](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/instance-constructors)  

```C#
NativeMenu mainMenu = new NativeMenu("NucleiLite", "Main Menu");
```  

A new NativeMenu object is created called "mainMenu" with a title of "NucleiLite" and a subtitle of "Main Menu". The NativeMenu is an object that can be displayed on the player's screen and can contain a variety of different menu items.


```C#
menuPool.Add(mainMenu);
```  

Once the NativeMenu is created, it is added to the ObjectPool so that it can be easily managed and updated. The above code **adds** the mainMenu object to the ObjectPool named "menuPool". By adding the NativeMenu to the ObjectPool, the menu can be easily accessed and updated by the code. This allows for a more efficient and organized approach to managing the menu and its contents.

Overall, creating a NativeMenu and adding it to the ObjectPool allows for the creation of a customizable menu that can be easily managed and updated.

```C#
private void OnTick(object sender, EventArgs e)
{
    menuPool.Process();
}
```  

The **menuPool.Process()** line is called within the OnTick method. This line calls the Process method of the ObjectPool named "menuPool". The Process method updates all of the objects contained in the ObjectPool, including the NativeMenu that was added earlier in the code.

By calling the Process method of the menuPool within the Tick event handler, the menu is updated every game tick. This allows the menu to be responsive and up-to-date with the game state. Overall, using the Tick event and the Process method of the ObjectPool allows for efficient and reliable updating of the menu and its contents.

You can learn more about the **ObjectPool** the **NativeMenu** and any other **objects** associated with **LemonUI** by inspecting the **code** - if you don't know how to, have a look at [Documentation](https://github.com/KimonoBoy/SHVDNTutorial-NucleiLite/wiki/NucleiLite---Mod-Menu#documentation)  

## Creating SubMenus
We'll implement the different **scripts** soon enough, but as shown by the **images** in the beginning of this section, we've divided our **Menu** into smaller categories - **PlayerMenu**, **VehicleSpawner** and **Weapons** so let's create these **SubMenus** first  

1. **Copy** and **Paste** the below code to your **Main.cs** class  

```C#
using System;
using System.Windows.Forms;
using GTA;
using LemonUI;
using LemonUI.Menus;

namespace NucleiLite
{
    public class Main : Script
    {
        ObjectPool menuPool = new ObjectPool();
        NativeMenu mainMenu = new NativeMenu("NucleiLite", "Main Menu");
        NativeMenu playerMenu = new NativeMenu("NucleiLite", "Player Menu");
        NativeMenu vehicleSpawnerMenu = new NativeMenu("NucleiLite", "Vehicle Spawner Menu");
        NativeMenu weaponsMenu = new NativeMenu("NucleiLite", "Weapons Menu");

        public Main()
        {
            mainMenu.AddSubMenu(playerMenu);
            mainMenu.AddSubMenu(vehicleSpawnerMenu);
            mainMenu.AddSubMenu(weaponsMenu);

            menuPool.Add(mainMenu);
            menuPool.Add(playerMenu);
            menuPool.Add(vehicleSpawnerMenu);
            menuPool.Add(weaponsMenu);

            KeyDown += OnKeyDown;
            Tick += OnTick;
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

2. **Build** and **Reload()** and you should see the following  

![image](https://user-images.githubusercontent.com/126190439/227709527-2883fe53-646a-44ea-ac53-5ad2f0d78493.png)  

### Code Breakdown - Simplified
Let's have a look  

```C#
        NativeMenu playerMenu = new NativeMenu("NucleiLite", "Player Menu");
        NativeMenu vehicleSpawnerMenu = new NativeMenu("NucleiLite", "Vehicle Spawner Menu");
        NativeMenu weaponsMenu = new NativeMenu("NucleiLite", "Weapons Menu");
```  

We've created all the **submenus** just like we did the **mainMenu** - we've set the **title** for all of them to be **NucleiLite** as this is the **Banner** title and should remain the same for all menus.  

```C#
            mainMenu.AddSubMenu(playerMenu);
            mainMenu.AddSubMenu(vehicleSpawnerMenu);
            mainMenu.AddSubMenu(weaponsMenu);
```  

We use the **AddSubMenu()** method defined in the **NativeMenu** class to **add** a **subMenu** to the **selected** **menu** (it takes another **NativeMenu** as a parameter (input))  

```C#
            menuPool.Add(mainMenu);
            menuPool.Add(playerMenu);
            menuPool.Add(vehicleSpawnerMenu);
            menuPool.Add(weaponsMenu);
```

Just like we added the **mainMenu** to the **menuPool** we need to add any other **menu** to the **pool** as well, even the **subMenus**  

## Implementing Fix Player Script
Now that our menus are set-up and ready to be used, let's create the **Fix Player Script** inside our **Player Menu** - this **script** does the same as the one we **created** together earlier, except its now **activated** by the **menu** rather than a **KeyPress**  

### The Code

1. **Copy** and **Paste** the below code  

```C#
using System;
using System.Windows.Forms;
using GTA;
using LemonUI;
using LemonUI.Menus;

namespace NucleiLite
{
    public class Main : Script
    {
        ObjectPool menuPool = new ObjectPool();
        NativeMenu mainMenu = new NativeMenu("NucleiLite", "Main Menu");
        NativeMenu playerMenu = new NativeMenu("NucleiLite", "Player Menu");
        NativeMenu vehicleSpawnerMenu = new NativeMenu("NucleiLite", "Vehicle Spawner Menu");
        NativeMenu weaponsMenu = new NativeMenu("NucleiLite", "Weapons Menu");

        public Main()
        {
            mainMenu.AddSubMenu(playerMenu);
            mainMenu.AddSubMenu(vehicleSpawnerMenu);
            mainMenu.AddSubMenu(weaponsMenu);

            menuPool.Add(mainMenu);
            menuPool.Add(playerMenu);
            menuPool.Add(vehicleSpawnerMenu);
            menuPool.Add(weaponsMenu);

            NativeItem itemFixPlayer = new NativeItem("Fix Player", "Restores Player's Health and Armor");
            itemFixPlayer.Activated += (sender, args) =>
            {
                Game.Player.Character.Health = Game.Player.Character.MaxHealth;
                Game.Player.Character.Armor = Game.Player.MaxArmor;
                Notification.Show("Health and Armor Restored!");
            };
            playerMenu.Add(itemFixPlayer);

            KeyDown += OnKeyDown;
            Tick += OnTick;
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

2. **Build** and **Reload()**, open your **Menu** **F5** and **Select** **Player Menu** and then **select** **Fix Player** and you should see the following  

![image](https://user-images.githubusercontent.com/126190439/227710044-11d9f625-344e-4b3a-9851-538ba903f529.png)  

3. **Press** the **Enter** key to **activate** the **script**  

![image](https://user-images.githubusercontent.com/126190439/227717094-c84b9748-c9d2-472b-ad57-f19079a8db91.png)  

Alright, before we continue, our code is becoming cluttered, let's clean it up  

1. **Copy** and **Paste** the below code  

```C#
using System;
using System.Windows.Forms;
using GTA;
using LemonUI;
using LemonUI.Menus;

namespace NucleiLite
{
    public class Main : Script
    {
        ObjectPool menuPool = new ObjectPool();
        NativeMenu mainMenu = new NativeMenu("NucleiLite", "Main Menu");
        NativeMenu playerMenu = new NativeMenu("NucleiLite", "Player Menu");
        NativeMenu vehicleSpawnerMenu = new NativeMenu("NucleiLite", "Vehicle Spawner Menu");
        NativeMenu weaponsMenu = new NativeMenu("NucleiLite", "Weapons Menu");

        public Main()
        {
            CreateMenus();

            KeyDown += OnKeyDown;
            Tick += OnTick;
        }

        private void CreateMenus()
        {
            mainMenu.AddSubMenu(playerMenu);
            mainMenu.AddSubMenu(vehicleSpawnerMenu);
            mainMenu.AddSubMenu(weaponsMenu);

            menuPool.Add(mainMenu);
            menuPool.Add(playerMenu);
            menuPool.Add(vehicleSpawnerMenu);
            menuPool.Add(weaponsMenu);

            AddFixPlayer();
        }

        private void AddFixPlayer()
        {
            NativeItem itemFixPlayer = new NativeItem("Fix Player", "Restores Player's Health and Armor");
            itemFixPlayer.Activated += (sender, args) =>
            {
                Game.Player.Character.Health = Game.Player.Character.MaxHealth;
                Game.Player.Character.Armor = Game.Player.MaxArmor;
                Notification.Show("Health and Armor Restored!");
            };
            playerMenu.Add(itemFixPlayer);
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

2. **Build** and **Reload()** and **test** it  

### Code Breakdown - Simplified
A few new things are going on here, and they might seem confusing, but let's give it a try  

```C#
        private void AddFixPlayer()
        {
            NativeItem itemFixPlayer = new NativeItem("Fix Player", "Restores Player's Health and Armor");
            itemFixPlayer.Activated += (sender, args) =>
            {
                Game.Player.Character.Health = Game.Player.Character.MaxHealth;
                Game.Player.Character.Armor = Game.Player.MaxArmor;
                Notification.Show("Health and Armor Restored!");
            };
            playerMenu.Add(itemFixPlayer);
        }
```

We've defined a new **method** called **AddFixPlayer** that returns nothing

```C#
NativeItem itemFixPlayer = new NativeItem("Fix Player", "Restores Player's Health and Armor");
```

The above code is based on the following **constructor** from the **NativeItem** class  

```C#
public NativeItem(string title, string description)
```

A **NativeItem** is **created** this item can be **activated** to perform a specific task we'll elaborate on that below  

```C#
itemFixPlayer.Activated += (sender, args) => { }
```

We call the **itemFixPlayer** defined just above - the **itemFixPlayer** has an **event** called **Activated**, this **event** is triggered when the user **activates** the item (typically by pressing **Enter**)  

The ```(sender, args) => { }``` is called an **anonymous method** where the ```(sender, args)``` is the **arguments/parameters/inputs** passed in and the ```=> { }``` defines the **task** to be performed, where everything inside the ```{ }``` will be performed, in our case it looks like the following  

```C#
            itemFixPlayer.Activated += (sender, args) =>
            {
                Game.Player.Character.Health = Game.Player.Character.MaxHealth;
                Game.Player.Character.Armor = Game.Player.MaxArmor;
                Notification.Show("Health and Armor Restored!");
            };
```  

So when the **itemFixPlayer** is **activated** (**Enter** pressed while the item is **Selected**) the **code** within the ```{ }``` is performed - **Setting Health to MaxHealth** and **Setting Armor to MaxArmor** and finally a **message** is displayed to the user, informing them about their **Health and Armor** being **restored**  

The above code would be the equivalent to the following  

```C#
        private void AddFixPlayer()
        {
            NativeItem itemFixPlayer = new NativeItem("Fix Player", "Restores Player's Health and Armor");
            itemFixPlayer.Activated += FixPlayer;
            playerMenu.Add(itemFixPlayer);
        }

        private void FixPlayer(object sender, EventArgs e)
        {
            Game.Player.Character.Health = Game.Player.Character.MaxHealth;
            Game.Player.Character.Armor = Game.Player.MaxArmor;
            Notification.Show("Health and Armor Restored!");
        }
```  

So for now, the **anonymous method** might seem overwhelming, but you'll see in our **Spawn Vehicle Script** why this is way easier than defining **named Methods**  

```C#
playerMenu.Add(itemFixPlayer);
```

Finally, we **add** the new **NativeItem** to it's associated **menu** which is the **playerMenu** in our **case**  

### Code Breakdown - Advanced
Let's dive a bit more into what an anonymous method is, and why it's a powerful tool, consider our code  

```C#
using System;
using System.Windows.Forms;
using GTA;
using LemonUI;
using LemonUI.Menus;

namespace NucleiLite
{
    public class Main : Script
    {
        ObjectPool menuPool = new ObjectPool();
        NativeMenu mainMenu = new NativeMenu("NucleiLite", "Main Menu");
        NativeMenu playerMenu = new NativeMenu("NucleiLite", "Player Menu");
        NativeMenu vehicleSpawnerMenu = new NativeMenu("NucleiLite", "Vehicle Spawner Menu");
        NativeMenu weaponsMenu = new NativeMenu("NucleiLite", "Weapons Menu");

        public Main()
        {
            CreateMenus();

            KeyDown += OnKeyDown;
            Tick += OnTick;
        }

        private void CreateMenus()
        {
            mainMenu.AddSubMenu(playerMenu);
            mainMenu.AddSubMenu(vehicleSpawnerMenu);
            mainMenu.AddSubMenu(weaponsMenu);

            menuPool.Add(mainMenu);
            menuPool.Add(playerMenu);
            menuPool.Add(vehicleSpawnerMenu);
            menuPool.Add(weaponsMenu);

            AddFixPlayer();
        }

        private void AddFixPlayer()
        {
            NativeItem itemFixPlayer = new NativeItem("Fix Player", "Restores Player's Health and Armor");
            itemFixPlayer.Activated += (sender, args) =>
            {
                Game.Player.Character.Health = Game.Player.Character.MaxHealth;
                Game.Player.Character.Armor = Game.Player.MaxArmor;
                Notification.Show("Health and Armor Restored!");
            };
            playerMenu.Add(itemFixPlayer);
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

Let's breakdown the **AddFixPlayer()** method  

```C#
private void AddFixPlayer()
{
    NativeItem itemFixPlayer = new NativeItem("Fix Player", "Restores Player's Health and Armor");
    itemFixPlayer.Activated += (sender, args) =>
    {
        Game.Player.Character.Health = Game.Player.Character.MaxHealth;
        Game.Player.Character.Armor = Game.Player.MaxArmor;
        Notification.Show("Health and Armor Restored!");
    };
    playerMenu.Add(itemFixPlayer);
}
```  

The **AddFixPlayer()** **method** adds a new item to the **playerMenu submenu** that will **restore** the **player's health** and **armor** when **activated**. Here's what it does in more detail  

```C#
NativeItem itemFixPlayer = new NativeItem("Fix Player", "Restores Player's Health and Armor");
```  

This line **creates** a new **instance of** the **NativeItem** class, which represents an **item** in a **LemonUI Menu**. This instance is named **itemFixPlayer**.

The **NativeItem constructor** we're using takes **two parameters**:

```C#
public NativeItem(string title, string description)
```

**string title**: Representing the **text** that will be **displayed** for the **item* in the **menu**. (In our case **Fix Player**)  

**string description**: Representing an optional **description** of the **item** that will be **displayed** in a tooltip at the bottom of the **menu** when the **item** is **highlighted**. (In our case **Restores Player's Health and Armor**)  

So when **AddFixPlayer()** is called, a new **NativeItem** instance is **created** with the name **Fix Player** and the description **Restores Player's Health and Armor**. This instance will be used as a **menu item** in the **playerMenu submenu**.  

There are **overloaded** **constructors** defined in the **NativeItem** **class** - an **overloaded** **constructor** is another **constructor** that **creates** the same **item** but with **different** **parameters** (**input**). If we go to the **Documentation** of the **NativeItem**, you'll notice there are three different **constructors**  

```C#
public NativeItem(string title)
            : this(title, string.Empty, string.Empty)
        {
        }
```

This only takes a **Title** and leaves the **Description** and the **AltTitle** blank   

```C#
public NativeItem(string title, string description)
            : this(title, description, string.Empty)
        {
        }
```

This is the one we're currently using. This takes a **Title** and a **Description** and leaves the **AltTitle** blank  

```C#
        public NativeItem(string title, string description, string altTitle)
        {
            //IL_0001: Unknown result type (might be due to invalid IL or missing references)
            //IL_0006: Unknown result type (might be due to invalid IL or missing references)
            //IL_000c: Unknown result type (might be due to invalid IL or missing references)
            //IL_0011: Unknown result type (might be due to invalid IL or missing references)
            //IL_0029: Unknown result type (might be due to invalid IL or missing references)
            //IL_002e: Unknown result type (might be due to invalid IL or missing references)
            //IL_0044: Unknown result type (might be due to invalid IL or missing references)
            //IL_0061: Unknown result type (might be due to invalid IL or missing references)
            this.title = new ScaledText(PointF.Empty, title, 0.345f);
            Description = description;
            this.altTitle = new ScaledText(PointF.Empty, altTitle, 0.345f);
        }

```

This takes a **Title**, a **Description** and an **AltTitle** (**Title** to the right of the **Menu**)  

You can learn more about **Overloaded** **Methods** and **Constructors** at [Constructor Overloading](https://www.geeksforgeeks.org/c-sharp-constructor-overloading/) - pretty much the same concept goes for **Methods**  

```C#
itemFixPlayer.Activated += (sender, args) =>
{
    Game.Player.Character.Health = Game.Player.Character.MaxHealth;
    Game.Player.Character.Armor = Game.Player.MaxArmor;
    Notification.Show("Health and Armor Restored!");
};
```  

After **creating** the **itemFixPlayer** instance, we use that **variable** and **add** an **event handler** for the **item's Activated event** using the **+=** operator. The **Activated event** is raised when the user **selects** the **item** and hits **Enter** in the **menu**.  

The **event handler** is defined using a **lambda expression**, which is a concise way of defining an **anonymous method**. The **lambda expression** takes **two parameters** (**inputs**), **sender** and **args**, the **sender** represents the **object** that **raised** the **event** and the **args** parameter represents any additional information or data related to the event that is being raised.  

You can learn more about **Lambda Expressions** at [Lambda Expressions](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions) and more about **Anonymous Methods** at [Anonymous Methods](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/delegates-with-named-vs-anonymous-methods)  

Inside the **code-block** ```{ }``` the **task** to **restore** the **Player's Health and Armor** is defined  

```C#
{
    Game.Player.Character.Health = Game.Player.Character.MaxHealth;
    Game.Player.Character.Armor = Game.Player.MaxArmor;
    Notification.Show("Health and Armor Restored!");
};
```

```C#
playerMenu.Add(itemFixPlayer);
```

Finally, we **add** the new **NativeItem** to it's associated **menu** which is the **playerMenu** in our **case**  

### Conclusion
We've implemented the **Fix Player Script** we've **created** earlier into our **Menu** - we can now **Restore Health and Armor** simply by selecting the **item** from our **Menu** 