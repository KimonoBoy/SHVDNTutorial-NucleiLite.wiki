In this section we'll be creating a **Script** that accepts a **Key**-input and **Toggles** the state of the **Player's** **Invincibility State** - when **Invincible** the **Player** takes no damage from anything.  

## The Code

1. **Create** a new **.cs** file called **PlayerInvincible.cs**  

2. **Copy** and **Paste** the following code to the newly created file  

```C#
using System;
using System.Windows.Forms;
using GTA;
using GTA.UI;

public class PlayerInvincible : Script
{
    public PlayerInvincible()
    {
        KeyDown += OnKeyDown;
    }

    public void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.I && e.Control)
        {
            if (Game.Player.Character.IsInvincible)
            {
                Game.Player.Character.IsInvincible = false;
                Notification.Show("You're no longer invincible.");
            } else
            {
                Game.Player.Character.IsInvincible = true;
                Notification.Show("You're now invincible.");
            }
        }
    }
}
```  

3. **Test** it in game by hitting **CTRL + I**. (Remember to **Reload()**)  

![image](https://user-images.githubusercontent.com/126190439/226104499-c426a864-6559-47cc-8dae-b9267d6012f3.png)  
