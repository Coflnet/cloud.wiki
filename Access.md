Every `Resource` also has an `Access` object. It is used to determine if some other `Resource` is allowed to Get/Write or change another.  
This also works cross server since the complete `ResourceReference` is included into the Access.
Furthermore complete `locations` or `regions` can be authorized.
