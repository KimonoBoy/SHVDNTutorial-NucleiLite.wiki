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

```C#
using GTA.Native;
using GTA.Math;
```

These two new **using**-statements are required to work with **GTA-positions** (and other **math** related features) and **GTA-Hashes**  

***  

```C#
    public void SpawnVehicle(VehicleHash vehicleHash)
    {
        Model vehicleModel = new Model(vehicleHash);
        vehicleModel.Request();

        Vector3 spawnPosition = Game.Player.Character.Position + Game.Player.Character.ForwardVector * 3.0f;
        float vehicleHeading = Game.Player.Character.Heading + 90.0f;

        GTA.Vehicle vehicle = World.CreateVehicle(vehicleModel, spawnPosition, vehicleHeading);

        vehicleModel.MarkAsNoLongerNeeded();
    }
```  

```C#
public void SpawnVehicle(VehicleHash vehicleHash)
```

We've created a new **method** that accepts one argument (input), the input is of **Data Type** **VehicleHash** - the **VehicleHash** determines which **Vehicle** to be **spawned** - you can see a full list of all available **VehicleHashes** at [VehicleHashes SHVDN3](https://nitanmarcel.github.io/scripthookvdotnet/scripting_v3/GTA.VehicleHash.html)  

***  

```C#
        Model vehicleModel = new Model(vehicleHash);
        vehicleModel.Request();
```

The **Model**-class is part of the **ScriptHookVDotNet**-library and it's used to **create** new **models** of **game-assets** - the ```vehicleModel.Request()``` requests the **asset**  

***  

```C#
Vector3 spawnPosition = Game.Player.Character.Position + Game.Player.Character.ForwardVector * 3.0f;
```

A **Vector3** is a position in game made of **x-coordinates**, **y-coordinates** and **z-coordinates** so we want our **variable** to hold our **characters** current position + an additional **ForwardVector** so that the **Vehicle** is not spawned directly on our **character**  

***  

```C#
float vehicleHeading = Game.Player.Character.Heading + 90.0f;
```

A **heading** is the **rotation** - so we get our **Character's** current **heading** plus an additional **90**-degrees - this makes the **driver**-seat be right infront of the **Character**  

***  

```C#
GTA.Vehicle vehicle = World.CreateVehicle(vehicleModel, spawnPosition, vehicleHeading);
```

Finally, we create the actual **vehicle** with the above created **variables** 
```World.CreateVehicle()``` takes **three** arguments (inputs) - the **model** to spawn, **where** to spawn it and its **rotation**  

***  

```C#
vehicleModel.MarkAsNoLongerNeeded();
```  

Once the **vehicle** is spawned, we don't need the **model** in memory anymore, so we remove it with the **MarkAsNoLongerNeeded()** method. This is always a good practice to perform on any **models** you **create** - for the three vehicle we've spawned it doesn't really matter, but if we're to create many more models, the **Game Engine** can quickly be overwhelmed if we don't remove the resources from memory when they are no longer needed.  

You're probably wondering how you're supposed to know all the different features of **ScriptHookVDotNet**, but don't worry, there is an actual complete documentation found at [ScriptHookVDotNet Documentation](https://nitanmarcel.github.io/scripthookvdotnet/scripting_v3/index.html) - here you can see a complete list of what's possible with **ScriptHookVDotNet** and which **libraries** to use.  

## Code Breakdown - Advanced
Let's make a better understanding of what's actually going on here  

```C#
using System;
using System.Windows.Forms;
using GTA;
using GTA.UI;
using GTA.Native;
using GTA.Math;
```

Remember earlier when we talked about the use of the **using-directives** and **namespaces**. This time around we use it to implement som new **libraries**, in our **VehicleSpawner** **script**, from the **ScriptHookVDotNet framework** (**GTA.Native** and **GTA.Math**)

You can see a full list of all valid **namespaces**, **objects** and their functionality at [ScriptHookVDotNet Documentation](https://nitanmarcel.github.io/scripthookvdotnet/scripting_v3)  

```C#
    public void SpawnVehicle(VehicleHash vehicleHash)
    {
        Model vehicleModel = new Model(vehicleHash);
        vehicleModel.Request();

        Vector3 spawnPosition = Game.Player.Character.Position + Game.Player.Character.ForwardVector * 3.0f;
        float vehicleHeading = Game.Player.Character.Heading + 90.0f;

        GTA.Vehicle vehicle = World.CreateVehicle(vehicleModel, spawnPosition, vehicleHeading);

        vehicleModel.MarkAsNoLongerNeeded();
    }
```

Let's have a look at the first line here  

```C#
public void SpawnVehicle(VehicleHash vehicleHash)
```

Declares a **public method** named **SpawnVehicle**, which takes a single **parameter** of type **VehicleHash**. 

**VehicleHash** is an **enum** type that represents the various types of **vehicles** that can be spawned in the game. This **enum** type is defined in the **ScriptHookVDotNet** library and contains values for all of the **vehicles** in the game, such as cars, motorcycles, planes, and boats.

By specifying the **VehicleHash** parameter in the method signature, the caller of this method must pass in a valid **VehicleHash** value to spawn the desired type of vehicle. For example, if the caller wants to spawn a car, they can pass in the **VehicleHash.Comet** value, which represents the **Comet** car in the game.

Overall, this method abstracts away the details of creating a new Vehicle object and setting its properties, such as its position and heading.

***

```C#
Model vehicleModel = new Model(vehicleHash);
```

**Creates** a **new** instance of the **Model class** and **assigns** it to the **vehicleModel variable**. The **Model class** is a type in the **ScriptHookVDotNet** library that represents a **3D model** of an **object** in the game, such as a **vehicle** or a **weapon**.

When a **new** **Model object** is **created**, it is **initialized** with the **3D model data** for the specified **vehicle** type, which is loaded from the game files. This allows the **game engine** to **create** and **manipulate** a **3D representation** of the **vehicle object** in **memory**.

Overall, this line of code sets up the **vehicleModel object** to be used to **create** a **new Vehicle** object later in the **method**. It ensures that the **3D model** data for the **vehicle type** is loaded into **memory**, so that it can be used to render the **vehicle** when it is **spawned** in the **game** world.

## Conclusion
We've created a **VehicleSpawner** **script** that can spawn any **Vehicle** in game, simply by passing in a **VehicleHash** to the **method** creating the **vehicle**  