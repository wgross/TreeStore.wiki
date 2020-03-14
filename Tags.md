Tags are TreeStores representations of data structures. They can be assigned to other item of the TreeStore file system like entities and relationships. Assigning a tag itself can be seen as a classification of an item. But a Tag can also add data properties called (facet properties) to a an item

## Creating Tags

Tags are created by creating an item in the /Tags directory: 
```powershell
PS> New-Item /Tags/t

Name ItemType Properties
---- -------- ----------
t        Tag {}
```
The Tag written to the pipe by the New-Item Cmdlet shows by default the tags name and the facet property names defined by it. After creation the tags doesn't have any properties.
