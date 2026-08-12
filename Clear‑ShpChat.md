## SYNOPSIS
Clears the running session conversation that Invoke-Shp continues by default.

## SYNTAX

```
Clear-ShpChat [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Resets the module-scoped conversation history to empty, so the next
Invoke-Shp call starts a fresh chat instead of continuing the previous
one.
Affects only the current PowerShell session; nothing is persisted
to disk.
View the running history with Get-ShpChat.

Invoke-Shp continues from the running conversation by default, so
Clear-ShpChat is the explicit way to start over - between unrelated
questions, before a one-off prompt that should not see prior context,
or whenever a long conversation has drifted off topic.
To bypass the
running conversation for a single call without resetting it, pass an
explicit -History to Invoke-Shp instead (it is stateless).
To keep the
conversation but make it small enough to continue, use Compress-ShpChat.

## EXAMPLES

### EXAMPLE 1
```
Clear-ShpChat
```

Forgets the running conversation so the next Invoke-Shp call begins a
new chat.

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

[Get-ShpChat]()

[Compress-ShpChat]()

[Invoke-Shp]()





