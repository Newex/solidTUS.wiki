# TusOptions

The options object can tune, various aspects of the SolidTUS library.

- `MetadataValidator`
- `MaxSize`
- `ExpirationStrategy`
- `SlidingInterval`
- `AbsoluteInterval`
- `AllowExpiredUploadsToContinue`
- `ExpirationJobRunnerInterval`
- `HasTermination`

### MetadaValidator
The metadata validator takes a function that takes the parsed key-value pairs and returns a boolean that indicates whether the metadata is valid.

```csharp
builder.Services
  .AddTus()
  .Configuration(options =>
  {
    options.MetadataValidator = (metadata) =>
      metadata.ContainsKey("filename")
      && metadata.ContainsKey("contentType");
  });
```

If no `MetadataValidator` is defined, SolidTUS will accept any uploads regardless of their metadata.

### MaxSize
The maximum allowed accepted TUS upload. Follows the [Tus-Max-Size](https://github.com/Newex/solidTUS/wiki/TUS-Termination) specification.  

Note: to change the actual upload limit, see: [Microsoft documentation](https://docs.microsoft.com/en-us/aspnet/core/mvc/models/file-uploads?view=aspnetcore-7.0#kestrel-maximum-request-body-size)

### ExpirationStrategy
This enum can have 4 values: `Never`, `AbsoluteExpiration`, `SlidingExpiration` or `SlideAfterAbsolute`.

**Never**  
No expiration for any uploads.

**AbsoluteExpiration**  
Is a fixed time set by when the upload was created.

![absolute_explanation](https://raw.githubusercontent.com/wiki/Newex/solidTUS/images/absolute_expiration.png)

**SlidingExpiration**  
Is calculated by the last time the upload was modified, which then starts the countdown to expiration.

![sliding_explanation](https://raw.githubusercontent.com/wiki/Newex/solidTUS/images/sliding_expiration.png)

**SlideAfterAbsolute**  
Is calculated by first having an absolute deadline. If the upload is still in progress after the absolute deadline, and an interruption occurs, then the sliding expiration will be used.

When the sliding expiration window is expired, the upload is considered expired.

![sliding_absolute_explanation](https://raw.githubusercontent.com/wiki/Newex/solidTUS/images/sliding_after_absolute.png)

### AllowExpiredUploadsToContinue
If set to true, then clients can still upload and continue an expired upload.

### ExpirationJobRunnerInterval
The time interval in which the background service will scan the folder for expired uploads.  
This will only occur if you have added the job runner in the startup configuration.

```csharp
builder.Services.AddTus().Configuration(options => { /* omitted */ })
  .WithExpirationJobRunner();
```

The default job runner will catch stale uploads. Uploads that have been initiated and then abandoned.  
You do not have to think about active uploads that have expired - because on each upload request the SolidTUS library will check if the upload has expired, IF the file or the global settings are NOT set to `ExpirationStrategy.Never`.

This means that if an upload has expired before the job runner has run, SolidTUS will detect this before accepting the upload and call the `ExpiredUploadAsync` method on `IExpiredUploadHandler` thereby handling the expired upload.

The default expired upload handler will delete both the incomplete upload and the related solidtus metadata json file. See [ExpiredUploadHandler](/Newex/solidTUS/wiki/ExpiredUploadHandler) for more explanations.

### HasTermination
Toggles if the server should advertise the TUS-Termination extension capability.

A client can send an `HTTP OPTION` request to the `TusCreation` endpoint whereby SolidTus will respond with the configured server capabilities.