## SYNOPSIS
Returns the per-session usage log of prompts, tokens, cost, and credits.

## SYNTAX

```
Get-ShpUsage [-Summary] [<CommonParameters>]
```

## DESCRIPTION
Reads the module-scoped usage log that Invoke-Shp appends to on every
call: one record per prompt capturing the timestamp, the model used, the
prompt text, prompt and completion token counts, the peak
single-request context-window occupancy (ContextTokens), the estimated
USD cost and credit count, the number of tool-calling iterations and
tool calls, the finish reason and the wall-clock duration.
Use it to
analyse how many tokens and credits a PowerShell session has spent.
With
-Summary it returns a single aggregate object (totals plus a per-model
breakdown) instead of the individual records.
The log is scoped to the
current PowerShell session and is not persisted to disk; reset it with
Clear-ShpUsage.

## EXAMPLES

### EXAMPLE 1
```
Get-ShpUsage
```

Lists every recorded call in the current session with its tokens, cost,
and credits.

### EXAMPLE 2
```
Get-ShpUsage -Summary
```

Shows the session totals (calls, tokens, cost, credits) and a per-model
breakdown.

## PARAMETERS

### -Summary
Return one aggregate object - total calls, prompt/completion/total
tokens, the peak context-window occupancy (ContextTokens, a maximum
rather than a sum), total cost in USD, total credits, and a per-model
breakdown - instead of the individual per-call records.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Management.Automation.PSCustomObject
### The per-call usage records, or - with -Summary - a single aggregate
### object with a ByModel breakdown.
## NOTES

## RELATED LINKS

[Clear-ShpUsage]()

[Invoke-Shp]()





