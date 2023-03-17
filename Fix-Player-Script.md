In this section, we will create a straightforward **Script** that allows the **Player** to restore their **Health** and **Armor** by **pressing** a **button**.

**Note**: _While we will briefly go over the **Setup** and **Testing** process again, this will not be done in every **Script** as it remains the same for all updates. Just keep in mind that whenever you add new scripts or modify existing ones, a reload is required._  

## Setup
Just like we did in our **Hello GTA V** **Script** from the previous section, we need to create a new **.cs** file. We'll call this one **FixPlayer.cs**  

1. **File** -> **New File...** (or **CTRL + Alt + Windows + N)  

![image](https://user-images.githubusercontent.com/126190439/225763020-348c31a0-bac3-4285-8679-4a4cf452ef6d.png)  

2. Give it a name **FixPlayer.cs** and hit **Enter**  

![image](https://user-images.githubusercontent.com/126190439/225763107-b221060b-6d02-4fc4-bfc4-c4b42b72f8d1.png)  

3. In the **Browse** window that appears locate your **scripts** folder inside your **GTA V** folder  

![Create File - Browse Fix Player](https://user-images.githubusercontent.com/126190439/225763490-fca6f0b9-422f-4d7d-92a6-bc50663c9249.png)  

4. **Press** the **Create File** button and you should be taken to the following **.cs** file  

![image](https://user-images.githubusercontent.com/126190439/225763604-41591305-4ef3-4e72-bae9-a139091bc4f2.png)  

## The Code
I'll provide you with the code, we'll break down the code in the **Code Breakdown** section - but for now, let's just make the **FixPlayer** script work

1. **Copy** and **Paste** the following code to your newly created file  

**FixPlayer.cs**
```C#
using System;
using System.Windows.Forms;
using GTA;
using GTA.UI;

public class FixPlayer : Script
{
    public FixPlayer()
    {
        KeyDown += OnKeyDown;
    }

    public void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.F && e.Control)
        {
            Game.Player.Character.Health = Game.Player.Character.MaxHealth;
            Game.Player.Character.Armor = Game.Player.MaxArmor;
            Notification.Show("Health and Armor Restored!");
        }
    }
}
```

2. **Save** the file

## Test
Just like we did before we need to reload our **Scripts**  

1. **Tap** back into your **Grand Theft Auto V**-environment and bring up the **Console** (**F4** by default)  

2. **Type** the exact _Reload()_ and hit **Enter**  

![image](https://user-images.githubusercontent.com/126190439/225765123-93b43424-12c1-4542-b2f7-c319010d3359.png)  

3. Once **Reloaded** hold down **CTRL** and press **F** and you should see the following  

![image](https://user-images.githubusercontent.com/126190439/225764656-4be060f1-c118-4710-9437-66549356e43a.png)  

Also notice how your **Health** and **Armor** is restored.

## Code Breakdown
This is a simple script, yet if you're a newcomer, this might seem overwhelming, not to worry - we'll break it down.

```C#
using System;
using System.Windows.Forms;
using GTA;
using GTA.UI;
```

**C#** is a **Object-Oriented-Programming** language, meaning that each piece of software is composed of a lot of smaller objects that together combine the full software experience, our **FixPlayer.cs** and **HelloGTAV.cs** are both considered objects. Objects can be dependent on other **Libraries** or **Frameworks** and work together by adding **references** to these **Libraries** - **ScriptHookVDotNet** is one such **Framework** and we tell our **FixPlayer.cs** object to be dependent on and gain access to e.g. the **GTA** part of **ScriptHookVDotNet** by the **using** statement. 

So ```using``` allows us to reference other **Libraries** and use their functionality in our own code.



