### Uploading files
```golang
err = helpers.UploadFile(objectName string, data []byte, metadata map[string]string)
```

`objectName` is used to retrieve the file later, it should be prefixed with the module name to avoid overlaps
`metadata` can be nil, but it is recommended to store some data there, for example:
```golang
map[string]string{
                        "userid":    userID,
                        "channelid": channelID,
                        "guildid":   guildID,
                    }
```
and whatever else might be relevant.

### Retrieving files
```golang
data []byte, err = helpers.RetrieveFile(objectName string)
```
a file cache is already utilised in `RetrieveFile`, you don't have to cache it yourself.

### Deleting files
```golang
err = helpers.DeleteFile(objectName string)
```