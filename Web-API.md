Data about *modules* and *layouts* will probably be needed elsewhere.
So an API to get data will be needed.

### Possible Functions
- Get all *modules* of a certain scale and/or standard.
- Get all *modules* that are submitted to a *meeting* or *layout*.

Filtering on some common properties can be supported, for example *stations only*.

### Possible Formats
- Standard formats as JSON and XML. This will be hierarchical structured data. 
- Formats suitable for importing into spreadsheet applications such as CSV. This will be flattened record oriented data.

### Protection
- Only accessible over *https*.
- Using personal *API keys*. They can be granted and revoked for individual users.

### Protocols
- Support the *OPEN API* standards and metadata endpoints.
- Standard *https* GET requests, example 
> *https<span></span>://moduleregistry.eu/modules/h0?stationsonly=true&apikey=4FD10F99-28A7-4077-80A8-CC366643AFC2*.

