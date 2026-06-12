## SYNOPSIS
Returns the running session conversation Invoke-Shp continues by default.

## SYNTAX

```
Get-ShpChat [<CommonParameters>]
```

## DESCRIPTION
Reads the module-scoped conversation history of the most recent
Invoke-Shp exchange: one entry per turn, each with a role ('user' or
'assistant') and the message content.
Invoke-Shp records every call
here (except explicit -History calls, which stay stateless) and seeds
the next call from it by default, so follow-up prompts remember
earlier turns automatically.
The list is empty before the first call
or after Clear-ShpChat.
It is scoped to the current PowerShell
session and is not persisted to disk.

## EXAMPLES

### EXAMPLE 1
```
Get-ShpChat
```

Shows the running conversation (role and content for each turn) that
the next Invoke-Shp call will continue from.

## PARAMETERS

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Management.Automation.PSCustomObject
### Zero or more objects with role and content members, in turn order.
## NOTES

## RELATED LINKS

[Clear-ShpChat]()

[Invoke-Shp]()





