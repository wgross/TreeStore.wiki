Categories are meant to group similar entities together. If entites are the files of the TreeStore filesystem the categories are the directories. The Upmost category /Entites is always there and can't be removed but underneath it categories and subcategories may be created. 

## Creating Entites
A new category may be created with the New-Item cmdlet using the parameter -ItemType Category:
```powershell
PS> New-Item /Entities/example_category -ItemType Category

Name             ItemType
----             --------
example_category Category
```
