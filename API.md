# Introduction
This page include all API usage. When this api released, fs-h5@2.0.0 also relased with a new import change - promisify  API - for better usage. So this page only convers the promisify API.

## Definition

* entry

In HTML5 file system, when we try to get a directory or file, it returns an entry which contains some key properties. There are two kinds of entries, one is dirEntry and another one is fileEntry. And dirEntry share many properties in fileEntry. Most of them comes from interface Entry.

Following are properties fileEntry has:
```
fileEntry.isFile === true
fileEntry.isDirectory === false
fileEntry.name
fileEntry.fullPath
...

fileEntry.getMetadata(successCallback, opt_errorCallback);
fileEntry.remove(successCallback, opt_errorCallback);
fileEntry.moveTo(dirEntry, opt_newName, opt_successCallback, opt_errorCallback);
fileEntry.copyTo(dirEntry, opt_newName, opt_successCallback, opt_errorCallback);
fileEntry.getParent(successCallback, opt_errorCallback);
fileEntry.toURL(opt_mimeType);

fileEntry.file(successCallback, opt_errorCallback);
fileEntry.createWriter(successCallback, opt_errorCallback);
```

The reason why it talks about fileEntry above is sometimes you may need to perform operations that can only be performed on real fileEntry.  And in order to make it open to you, fs will return entry as a optional argument in tail in call back.

* error
When error happened, fs will drocate the error to a new created Error with human-friendly message and throw it out. Also, the original error object is referenced as property in the Error.


## Init
Before any operations,  init the local file system is required.

```
fs.init(bytes).then(onSuccess, onError)
```

When it is succeed, real file system object whill passed in the onSuccess as the first argument.


## Create entry

* create directory

```
fs.mkdir(path).then(onSuccess, onError)
```
@path: String, Eg. '/notes/today/'

* create file & write to file

```
fs.writeFile(path, data).then(onSuccess, onError)
```
@path: String
