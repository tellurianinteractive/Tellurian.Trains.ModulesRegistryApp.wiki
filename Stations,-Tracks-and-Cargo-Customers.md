### Station
In addition to the data about *modules* above, stations need more data:
- **Full Name** of station. It defaults to the module full name if the stations is only one module.
- **Signature** is the short abbreviation for the station.
- **Is Shadow** YES/NO where NO is default. Set YES if the station *may* be used as a *shadow station*.
- **Is Sack** YES/NO where NO is default. Set YES if the station is an sack station (no through tracks).
- **Is in Region** is an optional association with a *region*. In this case, the *region* is used for forwarding cargo when the station is *not* in the layout. When a station is in a *layout* shadow stations are often associated with one or several regions to forwards cargo to stations not present on the layout.
- **PDF Instruction** of how to operate the station. There can be only one document of this type. 

Stations are the only modules where you will be able to record train arrival/departure times, so event the simplest modules where timing should be recorded must be defined as a station with at least one track.

#### Station Track
As a minimum, all scheduled tracks must be defined.
- **Designation** which is a track number or some other short identification.
- **Display order** defines in which order tracks should be presented. Alphanumeric sort of *Designation* is not sufficient.
- **Is Siding** YES/NO where NO is default. Set YES if this is not a main line track.
- **Is Scheduled** YES/NO where YES is default. Only scheduled tracks will have scheduled arrivals and/or departures.
- **Is Electrified** if the track is considered to be electrified.
- **Is One Way** YES/NO where NO is default. Set YES if this track only can be used in one direction.
- **Max Train Length** for the track in real meters (not scale meters).
- **Platform Length** only of there is a platform at either side of the track. If there are platforms on both sides, use the length of the longest.
- **Speed Limit** for the track.
- **Usage Note** an optional short description of how the track is intended to be used.

#### Station Customer
A station may have zero or any number of cargo customers. Properties for each customer:
- **Name** of customer.
- **Opened Year** is the year from when the customer existed at the station. Optional.
- **Closed Year** is the year from when the customer no longer existed at the station. Optional.
- **Track or Area** is the default track or loading area where the customer ships and receive cargo. The track or area does not need to be defined as a *station track*, and it can be overridden for specific arriving or departing cargo.
- **Track or Area Color** is an optional way to add colouring to the waybills to easier find where to load or unload.

#### Station Customer Cargo Flow
For each station customer any number of inbound or outbound quantities of specific cargo can be defined:
- **Type of Cargo** from a predefined set of cargo, which are [NMH-encoded](https://uic.org/freight/freight-IT/article/nhm).
- **Required Wagon Classes** is only specified to override default defined for the type of cargo.
- **Direction** as *inbound*, *outbound*, *import*, *export*, the two latter suitable for harbours, terminals, etc.
- **Operating Days** when shipping or expect receiving.
- **Quantity** expressed as *wagons*, but prepared to be extended to *cubic metres*, *tonnes* or *pieces*. However, this requires detailed data about wagon capacity.
- **Package Unit** is optional and can be one of a set of system fixed values, i.e. *barrels* or *20" Standard Container*. 
- **Ready time** defines when either when cargo is ready to be shipped or when it is unloaded. This intended to be resolved when printing loading or unloading instructions on waybills.
- **Track or Area** only if overriding default for customer.
- **Track or Area Color** if overriding default for customer.
- **From Year** is the year from when this cargo apply. Optional.
- **UpTo Year** is the year from when this cargo no longer apply. Optional.

You find more information of how data about *station customers* are intended to be used i the 
[documentation of the timetable planning app](https://github.com/tellurianinteractive/Tellurian.Trains.TimetablePlanningApp/wiki/Handling-Cargo).