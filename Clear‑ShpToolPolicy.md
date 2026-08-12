## SYNOPSIS
Removes the tool access policy, returning the tools to unrestricted.

## SYNTAX

```
Clear-ShpToolPolicy [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Discards the allow/deny rule set set by Set-ShpToolPolicy, so the file
and shell tools are permitted everywhere again - the module's default
when no policy has ever been applied.

This widens what the model may reach, so it supports ShouldProcess: run
it with -WhatIf first if you are not sure a policy is still wanted.

## EXAMPLES

### EXAMPLE 1
```
Clear-ShpToolPolicy
```

Removes the rule set; subsequent tool calls are unrestricted again.

## PARAMETERS

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### None.
## NOTES

## RELATED LINKS

[Set-ShpToolPolicy]()

[Get-ShpToolPolicy]()





