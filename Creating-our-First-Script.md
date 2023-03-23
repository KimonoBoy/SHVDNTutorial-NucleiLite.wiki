Welcome to the exciting world of Grand Theft Auto V scripting! In this section, we will dive into creating our very first script using ScriptHookVDotNet. We will keep it simple, with no code breakdown, and focus solely on how to create a new script and add it to the game. This will be a great starting point for those who are completely new to scripting and want to see how it's done in a straightforward and easy-to-follow manner. So buckle up, and let's get started on our first script!

## Creating a new Script File (VSCode)
1. **Open** your **Visual Studio Code**  

**Note**: _Feel free to follow the **Getting Started** section introduced in **VSCode** and return to this guide afterwards, else just close the page._  

2. Goto **File** -> **New File...** (or hit **CTRL + ALT + Windows + N**)  

![image](https://user-images.githubusercontent.com/126190439/225149124-ab544119-6867-49c5-989c-c48326e41304.png)  

3. In the new Window that appears type the following **HelloGTAV.cs**  

![image](https://user-images.githubusercontent.com/126190439/225149351-9b0984a3-9e57-4d66-9512-0acb05efe6f6.png)  

4. This will open up a **Browse Window**  

![VSCode NewFile Browser](https://user-images.githubusercontent.com/126190439/225152022-f18ae1d6-85b5-4053-affb-151fa206a289.png)  

5. Locate your **scripts** folder inside your **Grand Theft Auto V** folder  

**Note**: _If a **scripts** folder does not already exist, create one._  

6. Hit **Create File**  

![Create File - Browser](https://user-images.githubusercontent.com/126190439/225152932-9820bfda-2e1d-4951-988d-995f84860f09.png)  
 
You should now be taken to the newly created file inside your **VSCode** editor.  

![image](https://user-images.githubusercontent.com/126190439/225153431-44ca6e4c-3bb8-4784-9f9f-e2fc21afba6e.png)  

## Creating a Hello GTA V Notification Script
Before you continue - please do not let the below code throw you off, we will cover the code later, for now just follow the flow and if you fail, try again. You can do it.

1. In your new file, add the following:  

```C#
using System;
using System.Windows.Forms;
using GTA;
using GTA.UI;

public class HelloGTAV : Script
{
    public HelloGTAV()
    {
        KeyDown += OnKeyDown;
    }

    public void OnKeyDown(object sender, KeyEventArgs keyEventArgs)
    {
        if (keyEventArgs.KeyCode == Keys.L)
        {
            Notification.Show("Hello GTA V!");
        }
    }
}
```  

2. **Save** the file and tab back in to **GTA V**  

### Reloading Scripts

1. Once in **GTA V** hit the **F4** key and wait for the **ScriptHookVDotNet Console** to appear  

![image](https://user-images.githubusercontent.com/126190439/225154702-ae8e46bb-206a-4207-8047-0d7705cea0d0.png)  

2. **Type** out exactly the following: _Reload()_ and hit **Enter**  

![image](https://user-images.githubusercontent.com/126190439/225154866-d322a5cd-6c23-4b8a-83b2-57cd917bdec3.png)  

3. **Press** the **L** key, and you should see the following Notification in game  

![image](https://user-images.githubusercontent.com/126190439/225155055-32ff4bf9-c8d4-4e62-b53b-9bb5e25a9fed.png)

Congratulations, you've made your first **Script** for **GTA V**!