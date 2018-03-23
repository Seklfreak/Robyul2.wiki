### Uploading files
```golang
objectName, err = helpers.AddFile(name string, data []byte, metadata AddFileMetadata, source string, public bool)
```

`name` is used to retrieve the file later, it can and is recommended to be empty, robyul will generate an unique filename on it's own then.

`metadata` is a struct with metadata:
```golang
AddFileMetadata{
	Filename           string            // the actual file name, can be empty
	ChannelID          string            // the source channel ID, can be empty, but should be set if possible
	UserID             string            // the source user ID, can be empty, but should be set if possible
	AdditionalMetadata map[string]string // additional metadata attached to the object
}
```

`source` can not be empty, should be the module name

`public` if set to true, files can be retrieved via the robyul web proxy.


### Retrieving files
```golang
data, err = helpers.RetrieveFile(objectName string)
```
a file cache is already utilised in `RetrieveFile`, you don't have to cache it yourself.

```golang
link, err = GetFileLink(objectName string)
```
gets the public web url for a file, returns an error if the object is not set to be public.

### Deleting files
```golang
err = helpers.DeleteFile(objectName string)
```