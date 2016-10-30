Saturn72 has special ability to get all types matching specify criteria on-demand. 
This ability fulfilled by `ITypeFinder` derivative and is relevant to the entire `AppDomain`.

This is very strong feature and is recommended to be used in the `Common` and `Core` layers of your application (Dataccess, common, deep business logic layers etc.) and not in the public service layer and above.

Examine the `ITypeFinder` interface or `AppDomainTyupeFinderTests` to see how to use this capability and usage.
