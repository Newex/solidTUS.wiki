## Overview

The code is structured such that, there is a request pipeline consisting of these sections:

| Section | Description |
|------------|-------------|
|Pre-handler |The pre-handlers check the request, for correctness and if the file exist etc.|
|The user custom code |The user custom code, is defined by the user.|
|Post-handler |The post-handler runs while still in the user custom code, i.e. while still in the `Action` method.|
|Post-user code |The post-user code runs after the `Action` method.|

The reason for `post-handler` section to run while still in the `Action` method is because the http-headers are sent after the user code returns.  
Before the headers are sent, we want to write some metadata about the upload to the system and add some headers to the http response.  
Here in the `post-handler` section we can still fail either by having a wrong checksum or upload-data that exceeds the allowed limit etc.  
so we want to do some work that either is a success or a failure.

The `post-user` code section then changes the response status to conform to the specs, depending on whether it was a success or a failure.


### Pipelines / flows
There are 2 overall pipelines:

1. Creation pipeline
2. Upload pipeline

The creation pipeline handles the creation of metadata about the upload.  
The upload pipeline handles the upload of data and the metadata about the upload.

### Attributes / filters
Somewhat congruent to the aforementioned concepts, are 2 main `attributes`.

1. `TusCreationAttribute`
2. `TusUploadAttribute`

The `TusCreationAttribute` marks an endpoint which handles the following:

1. OPTIONS request, which are request that do service discovery. The server then responds with its capabilities.
2. POST request, which are creation request. The server accepts upload data if any, and responds with a 201 Created with a Location header set correctly. There are 3 different POST requests:  
a) A normal single file upload  
b) A parallel upload consisting of multiple parts, in which this request is a request for creating a new part.  
c) A merge upload, which is a request to create a single upload out of all the multiple parts.


The `TusUploadAttribute` marks an endpoint which handles the following:

1. HEAD request, which are request that checks the status of an unfinished upload.
2. PATCH request, which is an upload.