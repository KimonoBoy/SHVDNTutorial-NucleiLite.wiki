We've implemented two of our **scripts** so far - the **Invincible** as a **CheckBox** and the **Fix Player** as a regular **Item**. Now we want to **create** something a bit different, something called a **NativeListItem** - this is an **item** that can hold many different values to select from.

## The Code
Follow the instructions below  

1. **Copy** and **Paste** the following  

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
        NativeMenu playerMenu = new NativeMenu("NucleiLite", "Player Menu");
        NativeMenu vehicleSpawnerMenu = new NativeMenu("NucleiLite", "Vehicle Spawner Menu");
        NativeMenu weaponsMenu = new NativeMenu("NucleiLite", "Weapons Menu");

        public Main()
        {
            CreateMainMenu();
            CreatePlayerMenu();
            CreateVehicleSpawnerMenu();
            CreateWeaponsMenu();

            AddMenusToPool();

            KeyDown += OnKeyDown;
            Tick += OnTick;
        }

        private void CreateMainMenu()
        {
            mainMenu.AddSubMenu(playerMenu);
            mainMenu.AddSubMenu(vehicleSpawnerMenu);
            mainMenu.AddSubMenu(weaponsMenu);
        }

        private void CreatePlayerMenu()
        {
            // Fix Player
            NativeItem itemFixPlayer = new NativeItem("Fix Player", "Restores Player's Health and Armor");
            itemFixPlayer.Activated += (sender, args) =>
            {
                Game.Player.Character.Health = Game.Player.Character.MaxHealth;
                Game.Player.Character.Armor = Game.Player.MaxArmor;
                Notification.Show("Health and Armor Restored!");
            };
            playerMenu.Add(itemFixPlayer);

            // Invincible
            NativeCheckboxItem checkBoxInvincible = new NativeCheckboxItem("Invincible", "Your character can no longer die.");
            checkBoxInvincible.CheckboxChanged += (sender, args) =>
            {
                Game.Player.Character.IsInvincible = checkBoxInvincible.Checked;
                Notification.Show($"Invincible: {Game.Player.Character.IsInvincible}");
            };
            playerMenu.Add(checkBoxInvincible);

            // Wanted Level
            NativeListItem<int> listItemWantedLevel = new NativeListItem<int>("Wanted Level", "Adjust Player's Wanted Level.", 0, 1, 2, 3, 4, 5);
            listItemWantedLevel.ItemChanged += (sender, args) =>
            {
                Game.Player.WantedLevel = args.Object;
            };
            playerMenu.Add(listItemWantedLevel);
        }

        private void CreateWeaponsMenu()
        {
        }

        private void CreateVehicleSpawnerMenu()
        {
        }

        private void AddMenusToPool()
        {
            menuPool.Add(mainMenu);
            menuPool.Add(playerMenu);
            menuPool.Add(vehicleSpawnerMenu);
            menuPool.Add(weaponsMenu);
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

2. **Build**, **Reload()** and **Test** the **script** by **changing** the **Wanted Level** (Go **Left** or **Right** when the **Wanted Level** item is **selected**)  

![image](https://user-images.githubusercontent.com/126190439/227733041-17e11279-a540-4eb9-b3e1-3898941e2258.png)  
 
## Code Breakdown - Simplified
```C#
            // Wanted Level
            NativeListItem<int> listItemWantedLevel = new NativeListItem<int>("Wanted Level", "Adjust Player's Wanted Level.", 0, 1, 2, 3, 4, 5);
            listItemWantedLevel.ItemChanged += (sender, args) =>
            {
                Game.Player.WantedLevel = args.Object;
            };
            playerMenu.Add(listItemWantedLevel);
```  

The purpose of the **NativeListItem** is to **select** between a bunch of different values. The **List Item** can hold any value, from **strings** to **ints** to **floats** to **enums**, you can even specify the items to be **dynamic** and have the **List Item** determine it's value type at runtime - which basically means that the value type is determined when the application is running and not when building it.  

To define a **NativeListItem** we have to specify what **type** of **value** it can hold, so when we create it we do the following  

```C#
NativeListItem<int>
```

Saying: **Create** a **NativeListItem** that can store **int**-values, here is an example of a **NativeListItem** that can hold **string** values  

```C#
            NativeListItem<string> listItemHairColor = new NativeListItem<string>("Hair Color", "Change Hair Color", "Black", "White", "Blue", "Green");
            listItemHairColor.ItemChanged += (sender, args) =>
            {
                Notification.Show($"You've selected the Hair Color: {args.Object}");
            };
            playerMenu.Add(listItemHairColor);
```  

![image](https://user-images.githubusercontent.com/126190439/227733748-57779c47-f358-488c-be85-bd75c6003017.png)  

```C#
listItemWantedLevel.ItemChanged += (sender, args) =>
```

The **NativeListItem** has an **event** defined called **ItemChanged** which is an **event** that is triggered whenever the **value** of the **ListItem** changes  

```C#
Game.Player.WantedLevel = args.Object;
```  

Previously when we worked with **NativeItem** and **NativeCheckboxItem** we didn't use the **args** parameter we passed in, this time around we use it to get the **value** of the current **selected** object in our **NativeListItem**. If the **NativeListItem** is of type **int** the **.Object** will return an **int**-value, if the type is **string** the **.Object** will return a **string**-value, etc. The above code would be the equivalent of doing the following  

```C#
            // Wanted Level
            NativeListItem<int> listItemWantedLevel = new NativeListItem<int>("Wanted Level", "Adjust Player's Wanted Level.", 0, 1, 2, 3, 4, 5);
            listItemWantedLevel.ItemChanged += (sender, args) =>
            {
                Game.Player.WantedLevel = listItemWantedLevel.SelectedItem;
            };
            playerMenu.Add(listItemWantedLevel);
```

```C#
Game.Player.WantedLevel = listItemWantedLevel.SelectedItem;
```

That is, setting the **WantedLevel** equal to that of the **SelectedItem** of the **List Item**  

```C#
playerMenu.Add(listItemWantedLevel);
```

Like we always do - **adds** the **item** to the **menu**  

## Code Breakdown - Advanced

## Conclusion