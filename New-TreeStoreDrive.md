## Persistent TreeStore Drives

TreeStore drives use [LiteDb](http://www.litedb.org/) to store the data persistently. The database is opened None-exclusive to allow shared use between multiple powershell processes. 

Create a persistent drive based on a LiteDb database.
```powershell
PS> New-TreeStoreDrive -Name tree -TreeStorePath "c:\tmp\data.db"
```
Creating a TreeStore drive creates a function in your PowerShell environment "<name of the drive>:" to make it comfortable to switch to the drive:

```powershell
PS> gc Function:\tree:
Set-Location $MyInvocation.MyCommand.Name
```

## Non-Persistent (in memory) Drives

These drives are useful for testing purposes. Their content isn't shared between PowerShell processes. They also use LiteDb internally but are based on a MemoryStream instead of a FileStream.
```powershell
New-TreeStoreDrive -Name tree
```

## Using New-PSDrive

The New-TreeStoreDrive cmdlet calls internally the PowerShell provider frameworks 'NewDrive' method. It is possible to create a TreeStore drive without its custom cmdlet:
```powershell
New-PSDrive -Name tree -Root ..\jumps.db -PSProvider TreeStore
```
If you use this method to create the drive a drive switching function ins't created.

## Known Issues

Removing the drive with 'Remove-PSDrive' don't remove the drive switching function 

