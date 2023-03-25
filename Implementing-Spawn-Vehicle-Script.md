We've covered all the **scripts** in the **Player Menu** - now for a change, let's **create** our **Vehicle Spawner Menu**

## The Code
1. **Copy** and **Paste** the following code to your **Main.cs**  

```C#
using System;
using System.Linq;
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

        bool canSuperJump = false;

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

            // Super Jump
            NativeCheckboxItem checkBoxSuperJump = new NativeCheckboxItem("Super Jump", "Allows the Player to Jump higher than a building.");
            checkBoxSuperJump.CheckboxChanged += (sender, args) =>
            {
                canSuperJump = checkBoxSuperJump.Checked;
            };
            playerMenu.Add(checkBoxSuperJump);
        }

        private void CreateWeaponsMenu()
        {
        }

        private void CreateVehicleSpawnerMenu()
        {
            foreach(VehicleHash vehicleHash in Enum.GetValues(typeof(VehicleHash)))
            {
                var itemSpawnVehicle = new NativeItem(vehicleHash.ToString(), $"Spawns a {vehicleHash} right in front of you!");
                itemSpawnVehicle.Activated += (sender, args) =>
                {
                    var character = Game.Player.Character;

                    var vehicleModel = new Model(vehicleHash);
                    vehicleModel.Request();

                    var vehicle = World.CreateVehicle(vehicleModel, character.Position + character.ForwardVector * 3.0f, character.Heading + 90.0f);

                    vehicleModel.MarkAsNoLongerNeeded();

                    Notification.Show($"Vehicle: {Vehicle.GetModelDisplayName(vehicleModel)} has been spawned!");
                };
                vehicleSpawnerMenu.Add(itemSpawnVehicle);
            }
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

            if (canSuperJump)
            {
                Game.Player.SetSuperJumpThisFrame();
            }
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

2. **Build** and **Reload()**  

3. Go to your **Vehicle Spawner Menu** and **select** any **Vehicle** and hit **Enter**  

![image](https://user-images.githubusercontent.com/126190439/227743254-80e71839-c784-4bed-abee-3d76eedce3bf.png)  

**Note**: _The Spawner Menu in the game features all the vehicles available, making it a cumbersome task to locate your preferred vehicle. However, this is a deliberate decision to maintain the simplicity of NucleiLite's code. To discover ways to alleviate this issue, refer to the [Nuclei - Wiki](https://github.com/KimonoBoy/SHVDNTutorial-Nuclei/wiki)_  

## Code Breakdown - Simplified
Just like in our **scripting**-section, the **Spawn Vehicle Menu** is a bit more **complicated** than what we've **created** so far, but I believe in you!

```C#
        private void CreateVehicleSpawnerMenu()
        {
            foreach(VehicleHash vehicleHash in Enum.GetValues(typeof(VehicleHash)))
            {
                var itemSpawnVehicle = new NativeItem(vehicleHash.ToString(), $"Spawns a {vehicleHash} right in front of you!");
                itemSpawnVehicle.Activated += (sender, args) =>
                {
                    var character = Game.Player.Character;

                    var vehicleModel = new Model(vehicleHash);
                    vehicleModel.Request();

                    var vehicle = World.CreateVehicle(vehicleModel, character.Position + character.ForwardVector * 3.0f, character.Heading + 90.0f);

                    vehicleModel.MarkAsNoLongerNeeded();

                    Notification.Show($"Vehicle: {Vehicle.GetModelDisplayName(vehicleModel)} has been spawned!");
                };
                vehicleSpawnerMenu.Add(itemSpawnVehicle);
            }
        }
```  

Inside our **CreateVehicleSpawnerMenu()**-method we define a **loop** - we've glanced at **loops** in the **Give All Weapons Script**-simplified version and covered it somewhat more in-depth in the advanced section, however have a look at the below  

```C#
foreach(VehicleHash vehicleHash in Enum.GetValues(typeof(VehicleHash)))
```

Let's try to phrase it in a simple and human-readable manner: Take all **VehicleHashes** in the **collection** of all **VehicleHashes** and go through them one by one, for-each one you find do the following:  

**Create** a new **NativeItem** with the **Title** of the **VehicleHash** (e.g. **Annihilator**), give it a **Description** that matches the **VehicleHash**, set an **activated**-event for-each of them, when this **event** is triggered **create** a new **model** from the **vehicleHash**, from the **model** **create** the **Vehicle** by the **World.CreateVehicle()**-method **three** units away from the **Player** with the **Vehicle** facing with the **driver-seat** towards the **Player**, once spawned **clear** the **vehicleModel** from **resources**, finally **display** a **message** to the **Player** about the **Vehicle** being **spawned**, then **add** the **itemSpawnVehicle** to the **vehicleSpawnerMenu**  

See the **Advanced**-section for further information  

## Code Breakdown - Advanced

## Conclusion
