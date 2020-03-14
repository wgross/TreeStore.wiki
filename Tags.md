Tags are TreeStores representations of data structures. They can be assigned to other item of the TreeStore file system like entities and relationships. 

## Creating Tags
Tags are created by creating a new item in the /Tags directory: 
```powershell
PS> New-Item /Tags/t

Name ItemType Properties
---- -------- ----------
t        Tag {}
```
The Tag written to the pipe by the New-Item Cmdlet shows by default the tags name and the facet property names defined by it. After creation the tags doesn't have any properties.

Assigning an empty Tag can be seen as a classification of an item. But a Tag can also add data properties called (facet properties) to a an item.

### Creating Facet Properties
Facet properties are created as child items of a Tag. Their name is unique within the Tag and any property must have a data type assigned. Available data types are:
* String : a text of arbitrary length
* Bool: true or false
* DateTime: a date including a time [see MSDN](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)
* Decimal: a large decimal number [see MSDN](https://docs.microsoft.com/en-us/dotnet/api/system.decimal)
* Double: a floating pint number [see MSDN](https://docs.microsoft.com/en-us/dotnet/api/system.double)
* Guid: a gloabll unique identifier [see MSDN](https://docs.microsoft.com/en-us/dotnet/api/system.guid)
* Long: a number with decimals [see MSDN](https://docs.microsoft.com/en-us/dotnet/api/system.long)

Names of Facet Properties exclude names which are already used internally to describe Facet Properties. These are:
* Id
* Name
* ValueType
* ItemType

A Facet Property is created by creating a new item as child item to a Tag:
```powershell
PS> New-Item /Tags/t/p -ValueType String
                                      
Name      ItemType ValueType          
----      -------- ---------          
p    FacetProperty    String          
```

## Managing Tags and Facet Properties
It is possible to rearrange some aspects of TreeStores data model any any time after creation. 
### Copy Tags
Any Tag may be replicated with a different name by copying it.
```powershell
PS> Copy-Item -Path /Tags/t -Destination  /Tags/tt
```
A copy of a Tag will always replicate the source Tags Facet Properties with the same name and type. But these are different properties from the perspective of the data model.

### Copy Facet Properties Between Tags
If a Facet properties was created at a Tag and is needed by another Tag with the same definition (Name, ValueType) it can be copied to thie other tag:
```powershell
PS> Copy-Item -Path /Tags/t/p -Destination /Tags/tt
```

### Move Facet Properties Between Tags
A Facet property might be moved from one Tag to another. Any data assigned to Items which are annotated with the Tag will also show the assigned value. This is possible because the value is associated with the Facet Properties internal identifier. The properties name and association with a specific Tag is stored independently.
```powershell
PS> Copy-Item -Path /Tags/t/p -Destination /Tags/tt
```

### Rename Facet Properties
It is also to rename a property. The same restrictions to renaming apply as in creation of the property. Internal names and duplicate names aren't allowed.
```powershell
PS> Rename-Item -Path /Tags/t/p -NewName x
```


