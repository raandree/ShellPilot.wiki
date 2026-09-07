## SYNOPSIS
Lists the tools Invoke-Shp will offer the model on top of its built-ins.

## SYNTAX

```
Get-ShpTool [[-Name] <String>] [[-Origin] <String>] [<CommonParameters>]
```

## DESCRIPTION
Returns the user-defined tools registered with Register-ShpTool and the
tools contributed by MCP servers attached with Register-ShpMcpServer,
each as an object with the tool Name, its Origin, the backing Command
or Server, and the Description shown to the model.

Origin says where a tool came from and therefore what calling it does:
a User tool runs a PowerShell command in this session, while an Mcp
tool is dispatched over the protocol to a third-party process.
For an
MCP tool, Command holds the name the server itself uses, which is what
its own documentation refers to.

Lists registrations, not a Turn's loaded schemas.
With Invoke-Shp
-DeferredToolLoading, eligible dynamic schemas are offered only after
search_tools loads them, unless Tool was explicitly bound.

With nothing registered or attached the result is empty.

## EXAMPLES

### EXAMPLE 1
```
Get-ShpTool
```

Lists every extra tool Invoke-Shp will offer the model.

### EXAMPLE 2
```
Get-ShpTool -Origin Mcp
```

Lists only the tools contributed by attached MCP servers.

### EXAMPLE 3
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

### -Origin
Return only tools of this origin: User or Mcp.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Management.Automation.PSCustomObject
### One object per tool: Name, Origin, Command, Server, Description.
## NOTES

## RELATED LINKS

[Register-ShpTool]()

[Unregister-ShpTool]()

[Register-ShpMcpServer]()





