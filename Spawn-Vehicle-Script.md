We've covered a lot of **Player**-related **scripts**, they're all fine, but not that interresting - I bet some of you just want to **Spawn** and try out different **Vehicles** - so it's time. 

Let's start by a simple **Spawner** **script**

## The Code

1. **Create** a new file called **VehicleSpawner.cs**  

2. **Copy** and **Paste** the following code  

```C#
using System;
using System.Windows.Forms;
using GTA;
using GTA.UI;
using GTA.Native;
using GTA.Math;

public class VehicleSpawner : Script
{
    public VehicleSpawner()
    {
        KeyDown += OnKeyDown;
    }

    public void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.D1 && e.Control)
        {
            SpawnVehicle(VehicleHash.Adder);
        } else if (e.KeyCode == Keys.D2 && e.Control)
        {
            SpawnVehicle(VehicleHash.Annihilator);
        } else if (e.KeyCode == Keys.D3 && e.Control)
        {
            SpawnVehicle(VehicleHash.Formula);
        }
    }

    public void SpawnVehicle(VehicleHash vehicleHash)
    {
        Model vehicleModel = new Model(vehicleHash);
        vehicleModel.Request();

        Vector3 spawnPosition = Game.Player.Character.Position + Game.Player.Character.ForwardVector * 3.0f;
        float vehicleHeading = Game.Player.Character.Heading + 90.0f;

        GTA.Vehicle vehicle = World.CreateVehicle(vehicleModel, spawnPosition, vehicleHeading);

        vehicleModel.MarkAsNoLongerNeeded();
    }
}
```  

3. **Reload()** and press one of the following key combinations  

**CTRL + 1**: _Spawns **Adder**_  
**CTRL + 2**: _Spawns **Annihilator**_  
**CTRL + 3**: _Spawns **Formula**_  

![image](https://user-images.githubusercontent.com/126190439/226195055-5b2d015d-5016-46e9-bea4-a8e08bf2646b.png)  

## Code Breakdown - Simplified
A lot of new things are going on here - this is the hardest **script** we've made this far. Not to worry, I got you covered!  


