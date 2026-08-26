## SYNOPSIS
Removes the custom redaction rules added by Set-ShpRedactionPolicy.

## SYNTAX

```
Clear-ShpRedactionPolicy [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Discards the additional rule set, so only the module's built-in
patterns remain active - the state before Set-ShpRedactionPolicy was
ever called.
This does NOT disable redaction itself: the built-in
patterns keep applying until a call passes Invoke-Shp -DisableRedaction.

This narrows what gets redacted, so it supports ShouldProcess: run it
with -WhatIf first if you are not sure the custom rules are still
wanted.

## EXAMPLES

### EXAMPLE 1
```
Clear-ShpRedactionPolicy
```

Removes the custom rule set; only the built-in patterns apply after
this.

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

[Set-ShpRedactionPolicy]()

[Get-ShpRedactionPolicy]()





