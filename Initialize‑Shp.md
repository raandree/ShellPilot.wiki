## SYNOPSIS
Performs the GitHub OAuth device-code flow and caches the access token.

## SYNTAX

```
Initialize-Shp [[-TokenPath] <String>] [[-ClientId] <String>] [[-Scope] <String>] [-Force]
 [<CommonParameters>]
```

## DESCRIPTION
Uses the public VS Code GitHub Copilot Chat client_id to run the GitHub
device-code authorization flow.
The function prints a verification URL
and user code, opens the browser, copies the code to the clipboard,
polls GitHub until the user authorizes (or the code expires), and
writes the resulting OAuth token to -TokenPath for later reuse by
Get-ShpModel and Invoke-Shp.

## EXAMPLES

### EXAMPLE 1
```
Initialize-Shp
```

Authenticates interactively (if no cached token exists) and writes the
token to the default path.

### EXAMPLE 2
```
Initialize-Shp -Force
```

Forces a fresh device-code login even when a cached token is present.

## PARAMETERS

### -ClientId
OAuth client_id.
Default: the public VS Code Copilot Chat client.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: $script:DefaultClientId
Accept pipeline input: False
Accept wildcard characters: False
```

### -Force
Re-authenticate even if a token file already exists at -TokenPath.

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

### -Scope
OAuth scope requested during the device flow.
Default: read:user.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: Read:user
Accept pipeline input: False
Accept wildcard characters: False
```

### -TokenPath
File path for the cached token.
Default: .copilot-demo-token in your home directory (%USERPROFILE% on
Windows, $HOME on Linux/macOS).

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: $script:DefaultTokenPath
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.IO.FileInfo
### The file that contains the cached OAuth token.
## NOTES
Demo helper for PSConfEU 2026 "Reverse AI-ngineering".
Not for
production use; the token is stored unencrypted on disk.

## RELATED LINKS

[Get-ShpModel]()

[Invoke-Shp]()





