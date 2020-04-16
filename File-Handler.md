### File Handler

The file handler allows easy access to files as well as directories.

### Adapter

When creating a file handler you have the option of passing a file name adapter, file bytes adapter, or file adapter; this interface determines where the files will be on the server, as well as the content of those files.

#### File Name Adapter

The file name adapter determines at what context (relative to the handler's context) that the file will be placed at. This only controls the name, so any folders/directories that the file is in would not be renamed.

#### File Bytes Adapter

The file bytes adapter determines what data is sent to the user.

### Adding Files

#### Context

The context determines where or directory would be located (after the handler's context and before the file's name.

#### File Name

This determines what name to use for the file (instead of the given file name).

#### Preload

This determines if the server should read the file once and save that in memory, instead of reading the file each time a user accesses the context.

#### Walk

Walk determines if a directory should also include its inner directories.