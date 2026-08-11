## SYNOPSIS
Sets session-wide connection options for the ShellPilot cmdlets.

## SYNTAX

```
Set-ShpContext [[-TimeoutSec] <Int32>] [[-MaxRetryCount] <Int32>] [[-RetryDelaySec] <Int32>]
 [[-NetworkOutageToleranceSec] <Int32>] [[-MaxContextWindowTokens] <Int32>] [[-ApiBase] <String>]
 [[-ApiKey] <String>] [-PassThru] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Stores connection-level options in a module-scoped session context that
Invoke-Shp and the other API cmdlets apply when the matching parameter
is not supplied on the call.
The resolution precedence is always:
an explicit parameter wins, then this session context, then the built-in
default.
Only the parameters you pass are changed; the rest keep their
current value.
The context is held in memory for the current PowerShell
session and is never written to disk.
Read it with Get-ShpContext and
reset it with Clear-ShpContext.

The ApiBase and ApiKey options enable an opt-in alternative,
OpenAI-compatible backend (for example a self-hosted server).
They are
off unless you set them and are never a default; clear them to return to
the standard Copilot session-token authentication.

## EXAMPLES

### EXAMPLE 1
```
Set-ShpContext -TimeoutSec 30 -MaxRetryCount 5
```

Makes subsequent ShellPilot API calls time out after 30 seconds and
retry up to five times on a transient failure.

### EXAMPLE 2
```
Set-ShpContext -ApiBase 'http://localhost:11434/v1' -ApiKey 'sk-local'
```

Points ShellPilot at a local OpenAI-compatible server (opt-in).

## PARAMETERS

### -ApiBase
Opt-in base URL of an alternative, OpenAI-compatible endpoint to use
instead of the Copilot session endpoint.
Off unless set; never a
default.
Pair with -ApiKey for bearer authentication.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ApiKey
Opt-in API key (bearer token) sent when -ApiBase points at an
alternative backend.
Ignored when no ApiBase is set.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -MaxContextWindowTokens
Estimated-token budget for the accumulated conversation of a single
turn, above which Invoke-Shp elides the oldest tool results before the
next request.
Built-in default: 900000, which is a fallback rather than
any model's real window - set this to the model's own
MaxContextWindowTokens (see Get-ShpModel) to make the guard fire when it
should.
0 disables the guard.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -MaxRetryCount
Number of additional attempts made when a request fails with a transient
error (HTTP 429 or 5xx) before giving up.
Built-in default: 3.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -NetworkOutageToleranceSec
Wall-clock budget, in seconds, for riding out a connection-level network
outage - a dropped connection that returns no HTTP response.
Every API
call is retried until this many seconds have elapsed since the first
connection failure, then the error is rethrown.
Built-in default: 30.
0
disables outage tolerance.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return the updated context object after setting it.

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

### -RetryDelaySec
Base delay in seconds for the exponential backoff between retries.
Built-in default: 2.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -TimeoutSec
Per-request HTTP timeout in seconds applied to API calls when a call does
not specify its own.
Built-in default: 100.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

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

### None by default; the session context object when -PassThru is used.
## NOTES

## RELATED LINKS

[Get-ShpContext]()

[Clear-ShpContext]()





