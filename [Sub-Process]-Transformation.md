### Function Hierarchy:  
processGlobPatterns  
 * processGlobPattern  
   * getFilesToProcess  
     * getFileList  
   * applyPreProcessors  
     * applyProcessor  
   * convertFileToOutputFormats
     * convertFileToFormat  
       * detectInputType  
   * applyPostProcessors  
     * applyProcessor


### Process:
```
I. [FUTURE] If zipFiles, extract files from archive formats (zip, tar etc)  
II. processGlobPatterns  
  * Process each glob in the glob_patterns array, in series  
III. processGlobPattern (perhaps run these functions in series as well)  
  A. getFilesToProcess:  
    1. Get list of files from main glob (getFileList)  
      * Call node-glob with globOptions  
    2. Get list(s) of files from excludes filePaths matching the glob(s) (getFileList w/async series)  
      * Given multiple excludes, concat the filePath arrays and _.uniq the combined filePath[]  
    3. Exclude files  
      a) _.difference the main (includes) fileList by the excludes fileList  
      b) [FUTURE] _.difference any zipList files from list in mainGlob  
  B. Iterate through pre-processors, applying in series  
  C. If outputFileType exists, run convertFileToFormat(fileList, outputFileType, cb):  
      a. detectInputType(fileExt, cb) and err if we can't handle it  
        * We only have to do this because we're converting.  
      b. createReadStream if we can handle the input type  
      c. connect correct type of pipe to readStream (csv/tsv atm) (getConversionPipe)  
      d. cb pipe  
  D. Iterate through post-processors, applying in series  
    applyPostProcessors  
      applyProcessor  
  E. writeStream file to outputs folder  
  F. Add file to glob exclusion list  
  G. Cleanup extracted files  
IV. 
```

### Requirements:  
 1. Multiple glob patterns  
 2. In-order glob patterns  
 3. Pattern inclusion/exclusion  
 4. Remember processed files (and ignore via glob exclusion list in future globs)  
 5. pre- and post-processors
 7. File conversion [optionally to multiple output types]