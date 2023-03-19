We've covered a few different **scripts** such as **Fix Player** and **Invincible** all of which are **scripts** that only needs to be called once. But the **GTA Game Engine** also allows us to call **scripts** every frame - which is roughly 60 times per second. We use something called **Ticks** to perform these kind of tasks. The **experienced** section of this **script** will elaborate on the use of **Ticks** and how they work.

## The Code

1. **Create** a new **.cs** file called **SuperJump.cs**  

2. **Copy** and **Paste** the below code to your **SuperJump.cs** script  

```C#
using System;
using System.Windows.Forms;
using GTA;
using GTA.UI;

public class SuperJump : Script
{
    bool canSuperJump = false;

    public SuperJump()
    {
        KeyDown += OnKeyDown;
        Tick += OnTick;
    }

    public void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.J && e.Control)
        {
            canSuperJump = !canSuperJump;
            Notification.Show("Super Jump: " + canSuperJump.ToString());
        }
    }

    public void OnTick(object sender, EventArgs e)
    {
        if (canSuperJump)
        {
            Game.Player.SetSuperJumpThisFrame();
        }
    }
}
```  
3. **Reload()** and hit **CTRL + J** and you should see the following  

![image](https://user-images.githubusercontent.com/126190439/226182706-4af66f0e-23e9-468a-a6b6-5fe7d5c25875.png)
