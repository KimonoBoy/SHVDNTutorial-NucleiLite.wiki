We've made a **script** that can **Restore** **Health** and **Armor**, a **script** that can **Toggle** the **Player** **Invincible** and now we want to make a **script** that can adjust the **Player's** **Wanted Level**  

## The Code
Just like we did the other **scripts** we're going to **create** a new **.cs** file that represents our **WantedLevel.cs** **script**  

1. **Create** a new file called **WantedLevel.cs**  

2. **Copy** and **Paste** the below code into the new **WantedLevel.cs** file  

```C#
using System;
using System.Windows.Forms;
using GTA;
using GTA.UI;

public class WantedLevel : Script
{
    int wantedLevel = 0;

    public WantedLevel()
    {
        KeyDown += OnKeyDown;
    }

    public void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.Add || e.KeyCode == Keys.OemPlus)
        {
            AddOneStar();
        } else if (e.KeyCode == Keys.Subtract || e.KeyCode == Keys.OemMinus)
        {
            RemoveOneStar();
        }
    }

    public void AddOneStar()
    {
        Game.Player.WantedLevel += 1;
    }

    public void RemoveOneStar()
    {
        Game.Player.WantedLevel -= 1;
    }
}
```