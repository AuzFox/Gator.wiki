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

Gator bridges the gap between Crocotile3D and Godot by using Entities.
Entities are Godot scenes/nodes that are linked to objects and instances created in Crocotile via a user-defined tag.
Gator parses scene data exported from Crocotile and re-creates the C3D scene using Godot nodes and saved scenes.
All instance properties present on a linked C3D object will be assigned to the entity when building the scene in Godot.

Gator entities fall under three categories:
- `Scene` Entities
    - Instance Godot scenes during builds
    - Can be assigned instance properties
- `Empty` Entities
    - Create simple `Spatial` nodes with no script attached
    - Do not support instance properties
- `Ignored` Entities
    - Will be excluded from the scene in Godot

`Scene` entities are defined in Godot, but `Empty` and `Ignored` entities are configured within Crocotile. More info on that in the following sections.

# Preparing Godot Assets

**_NOTE:_**

Before explaining the way Gator entities are defined, it is important to understand the basics of resources in Godot.

In essence: resources are *data containers*. They can contain any GDScript built-in data type, can be saved/loaded from disk, and can easily be edited inside the Godot editor.

Godot has many built-in resource types, including things like textures and fonts, but also allows the user to define custom types.

Gator makes use of a few custom resource types (namely `GatorEntityDefinition` and `GatorEntityCollection`, explained in the following sections) to store information about entities the user creates.

For further reading about how resources work in Godot, see the [Additional Information](https://github.com/AuzFox/Gator/wiki/User-Guide/#additional-information) section.

## Creating Entity Types

A `GatorEntityDefinition` is a resource that defines the properties an entity will be assigned when the plugin builds the Crocotile scene.
It also holds a reference to a Godot `PackedScene`, which will be instanced into the current Godot scene tree when the C3D scene is built.

To create a new `GatorEntityDefinition` file:
- Right-click on the desired destination directory in Godot
- Select `New Resource...`
- Type "Gator" into the search bar
- Select `GatorEntityDefinition` and click `Create`
- Finally, name the file and click `Save`

The newly-created definition file should be assigned the following values by opening it in the Inspector:
- `Entity Tag`: A unique name for the entity type ("Coin", or "PlayerSpawn" for example.)
- `Scene`: A reference to a `PackedScene` to instance
- `Properties`: A dictionary of properties that each instance of the entity will be assigned
	- Each key must be a `String`, and can have any name
	- Each value will be used as the default value for the property, and can have any type that can be parsed by Godot's `str2var()` function

One `GatorEntityDefinition` resource should be created for each unique entity type needed for your project.
For example: while making a platformer, one could create definitions for player/enemy spawn points, item pickups, etc.

## Organizing Entity Types

A `GatorEntityCollection` is another `Resource` that simply contains a list of `GatorEntityDefinitions`.
Only one `GatorEntityCollection` is strictly required, but multiple different collections can be created to organize entity definitions.

Creating a `GatorEntityCollection` is done in the same way as creating a `GatorEntityDefinition`.
With the collection open in the Inspector, add entity definition files to the `Entity Definitions` array.

## Preparing the Godot Scene

A `GatorScene` node will act as the parent for all scenes/nodes generated by the plugin for a given C3D data file.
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
extends Spatial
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
