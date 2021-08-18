## Background
Modules, some of them stations, form the layout. For layout planning it is necessary to have drawings of all modules. For scheduling it is essential to have data about any main line junction, like stations, and distances between junctions/stations.

## Data handled

### Module
- **Full Name** of the module. This has not to be the *FREMO-identity*, because it will be deducted from other data.
- **Configuration Label** used as a suffix when a module has several configurations. Each configuration should be entered as a separate module, having the same name but each with a different *configuration labels*. Read more below.
- **Package Label** used if several modules are packed in one box, the label of the box is entered here. Read more below.
- **FREMO Number** if applicable. If provided, this is combined with the owning person's *FREMO owner signature* into a FREMO module identity.
- **Number of Sections** that the module consists of.
- **Scale** read [more](Scale-and-Standards).
- **Standard** read [more](Scale-and-Standards).
- **Theme** for the module, in addition to the general definition in the *standard*.
- **Represents Time Period** as a range of years that the module best represents.
- **Function State** tells if the module *planned*, *is under construction*, *under repair*, *ready to test*, *tested* or *approved*.
- **Landscape State** tells in what degree the module has landscape; *none*, *preparing*, *partially applied*, *fully applied simple*, *fully applied detailed* or *not applicable*.
- **Radius** for curve modules, using average radius for double track modules.
- **Angle** for curve modules.
- **Length** as the track length in real meters, or average length for double track. The *length* of the module will be (re)-calculated each time *angle* or *radius* is changed. You can then override the calculated length with any value.
- **Number of Through Tracks** is how many parallel tracks there are: 1 = single track, 2=double track etc. You also specify this for end modules like shadow stations, even if the tracks is not *through*. 
- **Max Speed** in km/h for trains passing the module.
- **Signal Option** NO/OPTIONAL/FIXED. Set OPTIONAL if the module has a signal shaft where signals can be mounted.
- **Catenary Option** NO/OPTIONAL/FIXED. Set OPTIONAL if the catenary can be removed.
- **Has Normal Tracks** YES/NO where YES is default.
- **Has Narrow Tracks** YES/NO where NO is default.
- **Is 2R** YES/NO where YES is default.
- **Is 3R** YES/NO where NO is default. Applies only to 1/87 normal track modules. Some modules can be operated in both 2R and 3R mode.
- **Has Turntable** YES/NO where NO is default. Set YES if the module/station has a turntable, or if its a separate turntable module.
- **Is Duckunder** YES/NO where NO is default. Set YES if the module is suitable as a duckunder.
- **Part of Station** is an optional reference to the *station* where the module is the station or a part of it.
- **Note** Anything else of importance for using the module in a layout.
- **DWG Drawing** is an *AutoCad* drawing of the module. There can be only one drawing of this type.
- **SKP Drawing** is a *SketchUp* drawing of the module. There can be only one drawing of this type. 
- **PDF Document** with additional description of module, including any images. It is *not* a replacement for entering data. There can be only one document of this type.

> A *module package* is a physical box containing one or several *modules*. 
It is identified with the *label* of the box.
When submitting modules to a *meeting*, it is always the *module package* that is submitted.
When submitting a module with several *module configurations*, this will also be submitted as a package, but with the restriction that only one *module configuration* in the package may be used, excluding the other ones.

> A *module configuration* is used when a module has sections that can be combined in more than one way.
> A module may have optional sections that influences the length and shape of the module.
> - Example: A module consists of four straight sections A, B, C and D. The gables between A-B, B-C and C-D are special, while gables at A and D are standard. 
This module will have up to four configurations: A-D, A-B-D, A-C-D and A-B-C-D. Each configuration need to be entered as a separate module with separate drawings. But each of these modules should have the same name, and only differ by its *configuration designation*.
> - Example: For a curve module with the same number of sections, the number of configurations can be higher, because a single curve often can be used as both a left and right turn. In an extreme case this will result in the following configurations; A-D, A-BL-D, A-BR-D, A-CL-D, A-CR-D, A-BL-CL-D, A-BL-CR-D, A-BR-CL-D, A-BR-CR-D, A-CL-BL-D, A-CL-BR-D, A-CR-BL-D and A-CR-BR-D. It is unrealistic to enter all these configurations as separate modules. Maybe a *package* with the four module is a better choice in this case.

#### Module Exit
A module exit is a gable where trains can enter and exit.
- **Direction** is either *westwards* or *eastwards*. A module can have several entries from the same direction. You, as a module owner, decides which end of the module that is *west* and *east*. The direction will be used in coming features.
- **Designation** is the short description of the module entry.
- **Gable Standard**, e.g. *B96-S*, *B88*, *Special* etc. Administrators can add gable standards as needed.

#### Module Ownership
In order to handle who may create, update and delete modules, the owners of the modules must be specified. A module can be owned by one or several individuals, or an association, or a combination of these. Module ownership is therefore defined like this:
- **Module** the module that is owned.
- **Personal Owner** or **Group Owner** which reference a *person* or a *group* respectively. A group owned module is collectively owned by the group.
- **Owner Share** expressed as the divisor. Example 2 means owning 1/2 and 3 means owning 1/3. In this way, any partial ownership can be specified without decimals.
- **Is Primary** is used when several owners and makes the owner's *FREMO owner signature* as prefix for the module identity.

It should be possible to transfer ownership to another *person* or *group*. In the case a personal owner don't want to administrer his modules, any person with *data management* permissions in the same group as the owner may also administer the module.

