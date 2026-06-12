## SYNOPSIS
Returns the session default model, reasoning effort, and output cap.

## SYNTAX

```
Get-ShpDefault [<CommonParameters>]
```

## DESCRIPTION
Reads the per-session defaults that Invoke-Shp applies when the matching
parameter is not supplied explicitly.
These are set with Select-ShpModel
and reset with Select-ShpModel -Clear.
A member is $null when no default
is set for it (Invoke-Shp then falls back to its own built-in default).

## EXAMPLES

### EXAMPLE 1
```
Get-ShpDefault
```

Shows the current session defaults for model, reasoning effort, and
maximum output tokens.

## PARAMETERS

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Management.Automation.PSCustomObject
### An object with Model, ReasoningEffort, and MaxOutputTokens members.
## NOTES

## RELATED LINKS

[Select-ShpModel]()

[Invoke-Shp]()





