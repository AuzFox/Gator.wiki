# Overview

This guide covers the process of integrating Gator into a Godot project, and can used as a reference of Gator's features.

# Contents

- [Installation](https://github.com/AuzFox/Gator/wiki/User-Guide/#installation)
- [Gator Workflow Overview](https://github.com/AuzFox/Gator/wiki/User-Guide/#gator-workflow-overview)
- [Preparing Godot Assets](https://github.com/AuzFox/Gator/wiki/User-Guide/#preparing-godot-assets)
    - [Creating Entity Types](https://github.com/AuzFox/Gator/wiki/User-Guide/#creating-entity-types)
    - [Organizing Entity Types](https://github.com/AuzFox/Gator/wiki/User-Guide/#organizing-entity-types)
    - [Preparing the Godot Scene](https://github.com/AuzFox/Gator/wiki/User-Guide/#preparing-the-godot-scene)
- [Creating Crocotile3D Scenes](https://github.com/AuzFox/Gator/wiki/User-Guide/#creating-crocotile3d-scenes)
- [Building](https://github.com/AuzFox/Gator/wiki/User-Guide/#building)
- [Using Object Properties in Godot](https://github.com/AuzFox/Gator/wiki/User-Guide/#using-object-properties-in-godot)
- [Gator Callbacks](https://github.com/AuzFox/Gator/wiki/User-Guide/#gator-callbacks)
- [Class Reference](https://github.com/AuzFox/Gator/wiki/User-Guide/#class-reference)
    - [`GatorEntityDefinition`](https://github.com/AuzFox/Gator/wiki/User-Guide/#gatorentitydefinition)
    - [`GatorEntityCollection`](https://github.com/AuzFox/Gator/wiki/User-Guide/#gatorentitycollection)
    - [`GatorScene`](https://github.com/AuzFox/Gator/wiki/User-Guide/#gatorscene)
- [Additional Information](https://github.com/AuzFox/Gator/wiki/User-Guide/#additional-information)

# Installation

To install Gator into a Godot project, download a release from the releases page and follow these steps:
- Extract the `gator` folder into the `res://addons` directory of your Godot project (Create one if needed)
- Open the project in Godot
- Go to `Project > Project Settings` and open the `Plugins` tab
- Check the `Enable` checkbox for the Gator plugin

# Gator Workflow Overview

Gator bridges the gap between Crocotile3D and Godot by using the concept of Entities.

Entities are Godot scenes/nodes that are linked to objects and instances created in Crocotile.
Gator parses scene data exported from Crocotile and re-creates the C3D scene using Godot nodes.

Gator is quite flexible with how entities are set up, but as a rule of thumb: complex entities are configured using Godot assets, and simpler entities are configured in Crocotile. More info on this in the following sections.

# Preparing Godot Assets

**_NOTE:_**

Before explaining the way Gator entities are defined, it is important to understand the basics of resources in Godot.

In essence: resources are *data containers*. They can contain any GDScript built-in data type, can be saved/loaded from disk, and can easily be edited inside the Godot editor.

Godot has many built-in resource types, including things like textures and fonts, but also allows the user to define custom resources with their own custom properties.

Gator makes use of a few custom resource types (namely `GatorEntityDefinition` and `GatorEntityCollection`, detailed in the following sections) to store information about entities the user creates.

For further reading about how resources work in Godot, see the [Additional Information](https://github.com/AuzFox/Gator/wiki/User-Guide/#additional-information) section.

## Creating Entity Types

A `GatorEntityDefinition` is a resource that defines the properties an entity will be assigned when the plugin builds the Crocotile scene.

To create a new `GatorEntityDefinition` file:
- Right-click on the desired destination directory in Godot
- Select `New Resource...`
- Type "Gator" into the search bar
- Select `GatorEntityDefinition` and click `Create`
- Finally, name the file and click `Save`

One `GatorEntityDefinition` resource should be created for each unique entity type needed for your project.
For example: while making a platformer game, one could create definitions for player/enemy spawn points, item pickups, etc.

To assign values to the file, double-click it to open the Inspector.

### `GatorEntityDefinition` Properties

Entity definitions have quite a few properties, but not all of them are used at once.
Each property is explained below:

### `Entity Tag`: `String`

The Entity Tag is a `String` that contains a unique name for the entity type.

The name can be anything you want, but it is recommended to name the entity after the object it represents. For example, when defining a coin pickup entity for a platformer game, you could name it "Coin".

### `Instance Type`: `Enum`

The Instance Type of an entity determines how it should be instanced when built.

There are two values available:
- `Scene`: Entities with this type will instance a saved Godot scene.
- `Node`: Entities with this type instance standalone nodes of any build-in type. For example, an Area (Godot 3)/Area3D (Godot 4).

When a instance type is selected, the Inspector will update with new properties that pertain to that type.

### `Scene`: `PackedScene` (Only available with `Scene` Instance Type)

This is a reference to the saved Godot scene to instance.

**_NOTE:_**

The data type that Godot uses for saved scenes is the `PackedScene` type, they can be assigned by dragging a scene file into the property slot in the Inspector.

For links to the official Godot documentation on `PackedScene`s, see the [Additional Information](https://github.com/AuzFox/Gator/wiki/User-Guide/#additional-information) section.

### `Node Type`: `String` (Only available with `Node` Instance Type)

The type of built-in node to instance.

**_NOTE:_**

This property is set differently depending on the version of Godot you are using.

In Godot 3, this property is just a plain `String`. Set it by typing the name of the desired node type. (Case-sensitive)

In Godot 4, clicking this property field will open a type selection dialog window.
Only types descending from Node should be used!

### `Node Script`: `Script` (Only available with `Node` Instance Type)

The script to attach to the instanced node.

**_NOTE:_**

This property is optional. If no script is assigned, no script will be attached.

### `Geometry Flags`: `Flags`

Flags for importing Crocotile3D geometry.

There are two flags available:
- `Visual`: When enabled, a textured mesh is generated using the geometry from the C3D object.
- `Collision`: When enabled, a collision mesh is generated using the geometry from the C3D object.

### `Collision Shape`: `Enum` (Only available if `Collision` Geometry Flag is enabled)

The type of collision shape to generate.

There are two values available:
- `Convex` (default)
- `Concave`

### `Collision Type`: `Enum` (Only available if `Collision` Geometry Flag is enabled)

The type of collision node to generate.

There are four values available, but the names and generated node types nodes vary depending on version of Godot you are using:

Godot 3:
- `StaticBody`
- `Area`
- `RigidBody` 
- `KinematicBody`

Godot 4:
- `StaticBody3D`
- `Area3D`
- `RigidBody3D`
- `CharacterBody3D`

### `Properties`: `Dictionary`

The default property values to assign to instances of the entity.

Each key in the dictionary must be a `String`, and can have any value that can be parsed by Godot's `str_2_var()` (Godot 3) / `str_to_var()` (Godot 4) function.

## Organizing Entity Types

A `GatorEntityCollection` is another resource that simply contains a list of `GatorEntityDefinition` files.
Only one `GatorEntityCollection` is strictly required, but multiple different collections can be created to organize entity definitions.

Creating a `GatorEntityCollection` is done in the same way as creating a `GatorEntityDefinition`.
With the collection open in the Inspector, add entity definition files to the `Entity Definitions` array.

## Preparing the Godot Scene

A `GatorScene` node will act as the parent for all scenes/nodes generated by the plugin for a given C3D scene file.

The `GatorScene` node type should be available when adding a new node into a Godot scene.

Multiple `GatorScene` nodes can be placed in the same scene, if desired. Each with different settings applied.

`GatorScene` nodes have the following properties:
- `Data File`: A reference to the scene data file exported from Crocotile3D
- `Entity Collection`: The `GatorEntityCollection` to use when building the entities in the data file
- `Scene Scale`: A multiplier for the scale of the C3D's coordinate system. A setting of 1 will build the scene at 1:1 scale
- `Use Global Origin`: When enabled, Godot's world origin will be used as the origin point for all instanced scenes/nodes, rather than the `GatorScene`'s origin

# Creating Crocotile3D Scenes

In the Crocotile3D scene, at least 1 object and instance should be created.
To associate an object with a Gator entity type, follow these steps:
- In Crocotile3D's Scene panel, right-click the object (not the instance) and select `Properties`
- Under the `Custom` section, create an Object property of type `String` with the name `gt-tag`
	- For the property value, enter the `Entity Tag` of the desired Gator entity
- Create an Instance property for each property that the Gator Entity defines
	- Properties of type `int` and `float` should be set to the `Number` type
	- Any other type must be set to the `String` type, and formatted according to `str2var()` parsing

Any Crocotile objects that lack a `gt-tag` property will be implicitly ignored by Gator.
Objects can also be explicitly ignored by giving them a `gt-ignore` Object property.

If an object is given a `gt-empty` Object property instead, it will be instanced as a plain `Spatial` node in Godot.

Finally, set the desired values for any properties on the instances in the scene.

When all objects and instances have been configured, go to the `Scene` tab and select `Export Scene Data` from the `Scene` menu.
Place the resulting file wherever you like, and be sure to set the `GatorScene`'s `Data File` property to the path to the file.

# Building

With all other steps completed, select the configured `GatorScene` node in Godot to reveal the `Build` button in the 3D scene toolbar.
Click `Build` to begin the build process, any errors will be printed to the `Output` console.

# Using Object Properties in Godot

If the root node of the Godot scene instanced by a `Scene` entity has a script attached, certain variables will automatically be assigned
data from that entity's instance if they are declared.
the following fields will be assigned:
- `properties`: Will be assigned a `Dictionary` containing all instance property values.
- `points`: Will be assigned a `Dictionary` containing all of the points defined by the object as local-space `Vector3` values.

Note that an object's points are defined per C3D object, and not per instance. All instances of an object will contain the same set of points.

# Gator Callbacks

If a `Scene` entity has a `tool` script attached to the toplevel node in it's scene, Gator will call a special callback.

The function `_on_build_completed()` will be called after the C3D scene has been finalized, in parent -> child order.

This can be used to perform additional configuration on the scene, or any other task the user may want.

# Class Reference

### GatorEntityDefinition

```gdscript
class_name GatorEntityDefinition
extends Resource
    var entity_tag: String # The unique name for this entity type
    var scene: PackedScene # The Godot scene to instance for this entity
    var properties: Dictionary # The default property values to assign to the entity
```

### GatorEntityCollection

```gdscript
class_name GatorEntityCollection
extends Resource
    var entity_definitions: Array[GatorEntityDefinition] # The entity definitions to use in the collection
```

### GatorScene

```gdscript
class_name GatorScene
extends Spatial (Godot 3) / Node3D (Godot 4)
	signal build_progress # Emitted after each build step, provides build progress percentage as a float
	signal build_success # Emitted when a build is successful
	signal build_fail # Emitted when a build fails

	var data_file: String # The path to the C3D scene data file to build
	var entity_collection: GatorEntityCollection # The entity collection to use during builds
	var scene_scale: float # Scale factor for the C3D scene
	var use_global_origin: bool # If true, use Godot's global origin as the C3D scene origin

	func build() -> void # Begin building the C3D scene. Listen to build_* signals for build status
```

# Additional Information

### 

For information about resources in Godot, check out the following links:
- [Official Godot Tutorial on Resources](https://docs.godotengine.org/en/stable/tutorials/scripting/resources.html)
- [Godot Documentation for the `Resource` Class](https://docs.godotengine.org/en/stable/classes/class_resource.html)
