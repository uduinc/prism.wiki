Prism will perform requests, transformations, multi-transformations, and transmissions:

If any step below null, the input is considered invalid and the request a failure.

### A. Requests: `// TODO`  
### B. Transformations:
 0. Load transformers
 1. Receive request  
   a. If path exists in conversion index, use converter (Ex: `.tsv` -> `.csv`)  
   b. If path exists in transformer index, use transformers (Ex: `.tsv` -> `.json`)  
   c. If path DNE, return null  
 2. Validate initial format; if invalid, return null.
 3. [Optional] [Future] Attempt to fix; return null if impossible.
 4. Transform via specified method, return null if error
 5. Output to file/stdout depending on user's request.
 6. Upsert manifest with file name, type, and ISO 8601 timestamp of time created/updated
 7. Send to post-process if requested by user.

### C. Multi-transformations:
 0. Same as *B0*
 1. [Optional] If archive, unpack archive with archive name, or specified output folder name
 2. If folder exists, init and apply the required transformation(s) to a specified list of files. Transformations can be applied via filetype, directory, or filename (priority to most specific)
 3. Copy all files not transformed to the output directory
 4. Verify manifest file contains all files in request
 5. Apply post-process (i.e. zip/tar etc) if necessary

### D. Transmissions: `// TODO`