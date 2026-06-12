## SYNOPSIS
Generates embedding vectors for one or more pieces of text.

## SYNTAX

```
Request-ShpEmbedding [-Text] <String[]> [[-Model] <String>] [[-TokenPath] <String>] [[-EditorVersion] <String>]
 [[-PluginVersion] <String>] [[-UserAgent] <String>] [[-IntegrationId] <String>]
 [<CommonParameters>]
```

## DESCRIPTION
Obtains a Copilot session token and posts the supplied text to the
embeddings endpoint, returning one object per input carrying its vector.
Combine the vectors with Get-ShpCosineSimilarity to rank texts by
semantic similarity for search or retrieval-augmented prompting.
Text
can be supplied from the pipeline; all inputs are sent in a single
request.
If the backend does not expose an embeddings endpoint the call
throws with a clear message.

## EXAMPLES

### EXAMPLE 1
```
Request-ShpEmbedding -Text 'PowerShell is a shell and scripting language.'
```

Returns the embedding vector for the sentence.

### EXAMPLE 2
```
Get-Content .\docs.txt | Request-ShpEmbedding -Model text-embedding-3-large
```

Embeds each line of a file using a specific model.

## PARAMETERS

### -EditorVersion
Editor-Version header value sent with the request.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: $script:DefaultEditorVersion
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
Position: 7
Default value: $script:DefaultIntegrationId
Accept pipeline input: False
Accept wildcard characters: False
```

### -Model
The embedding model id to use.
Defaults to text-embedding-3-small.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: Text-embedding-3-small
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
Position: 5
Default value: $script:DefaultPluginVersion
Accept pipeline input: False
Accept wildcard characters: False
```

### -Text
One or more strings to embed.
Mandatory.
Accepts pipeline input.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -TokenPath
Path to the cached OAuth token file.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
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
Position: 6
Default value: $script:DefaultUserAgent
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Management.Automation.PSCustomObject
### One object per input: Index, Text, Embedding (a double array), Model.
## NOTES

## RELATED LINKS

[Get-ShpCosineSimilarity]()





