## Background
Modules, some of them stations, form the layout. For layout planning it is necessary to have drawings of all modules. For scheduling it is essential to have data about any main line junction, like stations, and distances between junctions/stations.

## Data handled

### Module
- **Full Name** of the module.
- **Configuration Designation** used as a suffix when a module has several configurations. Each configuration should be entered as a separate module, having the same name but each with a different *configuration designation*.
- **Package Name** used if several modules are packed in one box, the name of the box is entered here.
- **FREMO Number** if applicable. If provided, this is combined with the owning person's *FREMO owner signature* into a FREMO module identity.
- **Scale** read [more](Scale-and-Standards).
- **Standard** read [more](Scale-and-Standards).
- **Theme** for the module, in addition to the general definition in the *standard*.
- **Time Period** as a range of years that the module best represents.
- **Function State** tells if the module *planned*, *is under construction*, *under repair*, *ready to test*, *tested* or *approved*.
- **Landscape State** tells in what degree the module has landscape; *none*, *preparing*, *partially applied*, *fully applied simple*, *fully applied detailed* or *not applicable*.
- **Radius** for curve modules, using average radius for double track modules.
- **Angle** for curve modules.
- **Length** as the track length in real meters, or average length for double track. The *length* of the module will be (re)-calculated each time *angle* or *radius* is changed. You can then override the calculated length with any value.
- **Number of Through Tracks** is how many parallel tracks there are: 1 = single track, 2=double track etc. You also specify this for end modules like shadow stations, even if the tracks is not *through*. 
- **Has Normal Tracks** YES/NO where YES is default.
- **Has Narrow Tracks** YES/NO where NO is default.
- **Is 2R** YES/NO where YES is default.
- **Is 3R** YES/NO where NO is default. Applies only to 1/87 normal track modules. Some modules can be operated in both 2R and 3R mode.
- **Is Signal** YES/NO where NO is default. Set YES if the module is a specific signal module that can be inserted some modules ahead/after a station.
- **Has Signal Shaft** YES/NO where NO is default. Set YES if the module has a signal shaft where signals can be mounted.
- **Has Turntable** YES/NO where NO is default. Set YES if the module/station has a turntable, or if its a separate turntable module.
- **Is Duckunder** YES/NO where NO is default. Set YES if the module is suitable as a duckunder.
- **Part of Station** is an optional reference to the *station* where the module is the station or a part of it.
- **Note** Anything else of importance for using the module in a layout.
- **DWG Drawing** of the module. There can be only one drawing of this type.
- **SKP Drawing** of the module. There can be only one drawing of this type. 
- **PDF Document** with additional description of module, including any images. It is *not* a replacement for entering data. There can be only one document of this type.
> A *module configuration* is used when a module has sections that can be combined in more than one way.
> A module may have optional sections that influences the length and shape of the module.
> - Example: A module consists of four sections A, B, C and D. The gables between A-B, B-C and C-D are special, while gables at A and D are standard. 
This module will have up to four configurations: A-D, A-B-D, A-C-D and A-B-C-D. Each configuration need to be entered as a separate module with separate drawings. But each of these modules should have the same name, and only differ by its *configuration designation*.

#### Module Gable
- **Gable Designation** is the short description of the gable, e.g. *1*, *2* or *East*, *West" or anything else the owner finds relevant.
- **Gable Standard**, e.g. *B96-S*, *B88*, *Special* etc. Administrators can add gable standards as needed.


#### Module Ownership
In order to handle who may create, update and delete modules, the owners of the modules must be specified. A module can be owned by one or several individuals, or an association, or a combination of these. Module ownership is therefore defined like this:
- **Module** the module that is owned.
- **Personal Owner** or **Group Owner** which reference a *person* or a *group* respectively. A *group* as *persons* as members.
- **Owner Share** expressed as the divisor. Example 2 means owning 1/2 and 3 means owning 1/3. In this way, any partial ownership can be specified without decimals.
- **Is Primary** is used when several owners and makes the owner's *FREMO owner signature* as prefix for the module identity.

It should be possible to transfer ownership to another *person* or *group*. In the case a personal owner don't want to administrer his modules, any person with *data management* permissions in the same group as the owner may also administer the module.

### Station
In addition to the data about *modules* above, stations need more data:
- **Full Name** of station. It defaults to the module full name if the stations is only one module.
- **Signature** is the short abbreviation for the station.
- **Is Shadow** YES/NO where NO is default. Set YES if the station *may* be used as a *shadow station*.
- **Is Junction** YES/NO where NO is default. This is simpler modules that is *not* a station but where the track divides.
- **Is End** YES/NO where NO is default. Set YES if the station is an end station (no through tracks).
- **Is in Region** is an optional association with a *region*. In this case, the *region* is used for forwarding cargo when the station is *not* in the layout. When a station is in a *layout* shadow stations are often associated with one or several regions to forwards cargo to stations not present on the layout.
- **PDF Instruction** of how to operate the station. There can be only one document of this type. 

Stations are the only modules where you will be able to record train arrival/departure times.

#### Station Track
As a minimum, all scheduled tracks must be defined.
- **Designation** which is a track number or some other short identification.
- **Display order** defines in which order tracks should be presented. Alphanumeric sort of *Designation* is not sufficient.
- **Is Siding** YES/NO where NO is default. Set YES if this is not a main line track.
- **Is Scheduled** YES/NO where YES is default. Only scheduled tracks will have scheduled arrivals and/or departures.
- **Has Catenary** if the track as a real catenary.
- **Max Train Length** for the track in real meters (not scale meters).
- **Platform Length** only of there is a platform at either side of the track. 
- **Speed Limit** for the track.
- **Usage Note** an optional short description of how the track is intended to be used.

#### Station Customer
A station may have zero or any number of cargo customers. Properties for each customer:
- **Name** of customer.
- **Opened Year** is the year from when the customer existed at the station. Optional.
- **Closed Year** is the year from when the customer no longer existed at the station. Optional.
- **Track or Area** is the default track or loading area where the customer ships and receive cargo. The track or area does not need to be defined as a *station track*, and it can be overridden for specific arriving or departing cargo.
- **Track or Area Color** is an optional way to add colouring to the waybills to easier find where to load or unload.

#### Station Customer Cargo
For each station customer any number of inbound or outbound quantities of specific cargo can be defined:
- **Type of Cargo** from a predefined set of cargo (maybe based on NHM-database?).
- **Required Wagon Classes** is only specified to override default defined for the type of cargo.
- **Direction** as *inbound*, *outbound*, *import*, *export*, the two latter suitable for harbours, terminals, etc.
- **Operating Days** when shipping or expect receiving.
- **Quantity** expressed as *wagons*, but prepared to be extended to *cubic metres*, *tonnes* or *pieces*. However, this requires detailed data about wagon capacity.
- **Ready time** defines when either when cargo is ready to be shipped or when it is unloaded. This intended to be resolved when printing loading or unloading instructions on waybills.
- **Track or Area** only if overriding default for customer.
- **Track or Area Color** if overriding default for customer.
- **From Year** is the year from when this cargo apply. Optional.
- **Upto Year** is the year from when this cargo no longer apply. Optional.

You find more information of how data about *station customers* are intended to be used i the 
[documentation of the timetable planning app](https://github.com/tellurianinteractive/Tellurian.Trains.TimetablePlanningApp/wiki/Handling-Cargo).