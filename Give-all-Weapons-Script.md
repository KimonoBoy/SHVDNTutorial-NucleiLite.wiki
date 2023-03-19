We've covered a lot in the last section about **VehicleSpawner**, this one is a tougher one as well - here we'll introduce **loops** which we will use to **loop** through all **Weapons** in **GTA V** and give the **Player** each and every one of them. Buckle up.  

## The Code
1. **Create** a new **.cs** file called **GivePlayerAllWeapons.cs**  

2. **Copy** and **Paste** the following code  

```C#
using System;
using System.Windows.Forms;
using GTA;
using GTA.UI;
using GTA.Native;

public class GivePlayerAllWeapons : Script
{
    public GivePlayerAllWeapons()
    {
        KeyDown += OnKeyDown;
    }

    public void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.NumPad0)
        {
            GiveAllWeapons();
        }
    }

    public void GiveAllWeapons()
    {
        foreach (WeaponHash weaponHash in Enum.GetValues(typeof(WeaponHash)))
        {
            Game.Player.Character.Weapons.Give(weaponHash, 100, true, true);
            Game.Player.Character.Weapons.Current.Ammo = Game.Player.Character.Weapons.Current.MaxAmmo;
        }
    }
}
```  

3. **Reload()** and hit **NumPad0** (if you don't have a **NumPad** assign a different **Key** in the **KeyDown** method)  

![image](https://user-images.githubusercontent.com/126190439/226214033-628f5b77-aa77-476a-9af9-afafeedb7736.png)  


