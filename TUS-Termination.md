# How to implement TUS-Termination
To implement the termination functionality you must ensure that the url path to the upload endpoint and the termination endpoint are the same.

```csharp
// Url example "/upload/myFileId123"
[TusUpload("upload/{fileId}")]
public async Task<ActionResult> Upload(string fileId, [FromServices] TusUploadContext context)
```
Then you can create a basic termination endpoint using regular ASP.NET Core like so:

```csharp
// Same url endpoint but for DELETE
[HttpDelete("upload/{fileId}")]
public async Task<ActionResult> Terminate(string fileId)
{
    // BODY
}
```

## Requirements
The specs for [TUS-Termination](https://tus.io/protocols/resumable-upload#termination) are:
- [x] If the upload file has been deleted you can return `NotFound 404` or `Gone 410`.  
- [x] If the upload has been fully uploaded - you must decide on your own how to handle this.  
- [x] If the upload file is in progress or paused, not yet fully uploaded, you can delete the file and return `NoContent 204`.

Example of this:

```csharp
[HttpDelete("upload/{fileId}")]
public async Task<ActionResult> Terminate(string fileId, CancellationToken cancellationToken)
{
    var info = await uploadMetaHandler.GetResourceAsync(fileId, cancellationToken);

    if (info is null)
    {
        // Should respond with 404
        // or if we know this existed
        // then 410 Gone
        return NotFound();
    }

    if (info.Done)
    {
        // SPECS does not specify what to do when
        // the upload IS finished!

        // We say "no" by 403 forbidden
        return Forbid();
    }

    // Delete info and file respond 204
    await uploadStorageHandler.DeleteFileAsync(info);
    return NoContent();
}
```

The `uploadMetaHandler` is an `IUploadMetaHandler`.  
The `uploadStorageHandler` is an `IUploadStorageHandler`.  
Both can be injected using DI via the `Controller` constructor.

After this remember to set `HasTermination` to true during startup.

```csharp
builder.Services.AddTus().Configuration(options =>
{
    options.HasTermination = true;
});
```

This will ensure that when a client does a service discovery via `HTTP OPTIONS` that this will respond with `Tus-Extension: termination` (omitted other extensions).

## Considerations
When implementing the delete function do consider how a malicious user would abuse this.

Do not blindly trust any user input.  
- Example if you have different `user-roles` should an `admin` be able to terminate an upload that is still in progress?  
- Do you ensure that the same user that initiated the upload is also the same that requested the termination?  
- Instead of deleting files should you move them to a "Trashcan" so the user can undo a termination?
- Is the file that is terminated actually the uploaded file and not a system file or any other file?

## Why not add Termination as an Attribute like the Upload?
I don't want to force library users on how to manage their files.

I also think that the implementation is easy enough and follow the ASP.NET coding "spirit".  
If you have an idea how this could look like from a users perspective and you want to contribute, please do not hesitate to do so.