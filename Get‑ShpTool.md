## SYNOPSIS
Lists the user-defined tools registered for Invoke-Shp.

## SYNTAX

```
Get-ShpTool [[-Name] <String>] [<CommonParameters>]
```

## DESCRIPTION
Returns the tools registered with Register-ShpTool in the current
session, each as an object with the tool Name, the backing Command, and
the Description shown to the model.
With no registrations the result is
empty.
Use this to review what extra tools Invoke-Shp will offer the
model on top of its built-in ones.

## EXAMPLES

### EXAMPLE 1
```
Get-ShpTool
```

Lists every user-defined tool registered in the session.

### EXAMPLE 2
```
Get-ShpTool -Name Get-*
```

Lists registered tools whose name starts with 'Get-'.

## PARAMETERS

### -Name
Optional tool name to filter by.
Returns only the matching tool when
supplied; supports wildcards.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: True
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Management.Automation.PSCustomObject
### One object per registered tool: Name, Command, Description.
## NOTES

## RELATED LINKS

[Register-ShpTool]()

[Unregister-ShpTool]()





