## SYNOPSIS
Lists the MCP servers attached to the current session.

## SYNTAX

```
Get-ShpMcpServer [[-Name] <String>] [-IncludeLog] [<CommonParameters>]
```

## DESCRIPTION
Returns one object per server attached with Register-ShpMcpServer,
reporting what it is, what it negotiated, and what it contributes to
the model's tool list.

Environment values are never shown, only the variable names.
An env
block is where a third-party server's API key goes.

SandboxRequested tells you the server's configuration asked for
sandboxing that ShellPilot does not implement, so the server is running
with your full privileges.
The registration warning says so once; this
property is how you find out afterwards.

Use -IncludeLog to see the tail of the server's standard-error output.
The protocol treats stderr as free-form logging, so output there does
not by itself mean anything is wrong - it is a diagnostic, not a
failure signal.

## EXAMPLES

### EXAMPLE 1
```
Get-ShpMcpServer
```

Lists every attached server with its state, era and tool count.

### EXAMPLE 2
```
Get-ShpMcpServer -Name files -IncludeLog
```

Shows one server including the tail of what it wrote to stderr.

## PARAMETERS

### -IncludeLog
Add a StderrLog property with the retained tail of the server's
standard-error output.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
Only return servers whose alias matches.
Supports wildcards.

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
### One ShellPilot.McpServer object per attached server.
## NOTES

## RELATED LINKS

[Register-ShpMcpServer]()

[Unregister-ShpMcpServer]()





