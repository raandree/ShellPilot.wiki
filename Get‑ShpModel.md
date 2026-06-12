## SYNOPSIS
Lists Copilot models available at one or more API endpoints.

## SYNTAX

```
Get-ShpModel [[-Endpoint] <String>] [[-TokenPath] <String>] [[-EditorVersion] <String>]
 [[-PluginVersion] <String>] [[-UserAgent] <String>] [[-IntegrationId] <String>]
 [<CommonParameters>]
```

## DESCRIPTION
Obtains a session token, then queries the /models endpoint for each
selected base URL and emits one object per model (Endpoint, Id,
ServiceType, and the Raw model record).
Endpoints that fail to respond
produce a warning rather than terminating the call.

## EXAMPLES

### EXAMPLE 1
```
Get-ShpModel
```

Lists the models available at the Enterprise endpoint.

### EXAMPLE 2
```
Get-ShpModel -Endpoint All | Sort-Object Id
```

Lists models across every known endpoint, sorted by id.

## PARAMETERS

### -EditorVersion
Editor-Version header value sent with the request.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: $script:DefaultEditorVersion
Accept pipeline input: False
Accept wildcard characters: False
```

### -Endpoint
Which endpoint(s) to query: Enterprise, Individual, Default, Session
(the per-account endpoint from the session token), or All.
Default: Enterprise.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: Enterprise
Accept pipeline input: False
Accept wildcard characters: False
```

### -IntegrationId
Copilot-Integration-Id header value sent with the request.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: $script:DefaultIntegrationId
Accept pipeline input: False
Accept wildcard characters: False
```

### -PluginVersion
Editor-Plugin-Version header value sent with the request.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: $script:DefaultPluginVersion
Accept pipeline input: False
Accept wildcard characters: False
```

### -TokenPath
Path to the cached OAuth token file.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: $script:DefaultTokenPath
Accept pipeline input: False
Accept wildcard characters: False
```

### -UserAgent
User-Agent header value sent with the request.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: $script:DefaultUserAgent
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Management.Automation.PSCustomObject
### One object per model with Endpoint, Id, ServiceType, MaxContextWindowTokens,
### MaxOutputTokens, ReasoningEfforts, and Raw members. The capability
### fields are populated from the model's advertised metadata when present
### (and are $null for endpoints that do not return it).
## NOTES

## RELATED LINKS

[Get-ShpModelName]()

[Invoke-Shp]()





