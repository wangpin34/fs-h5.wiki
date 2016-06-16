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

The reason why it talks about fileEntry above is sometimes you may need to perform operations that can only be performed on real fileEntry.  And in order to make it open to you, fs will return entry as a optional argument at tail in call back.

* error

When error happened, fs decorates the error to a new customized Error with human-friendly message and throw it out. Also, the original error object is referenced as property in the Error.

## Request quota
It's necessary to request quota if persistent storage required.

>To use PERSISTENT storage, you must obtain permission from the user to store peristent data. The same restriction doesn't apply to TEMPORARY storage because the browser may choose to evict temporarily stored data at its discretion.

```
fs.requestQuota(bytes).then( grantBytes => {
 //...
})
```

The default bytes is 10 MB if bytes is not prodived to this function.

## Init
Before any operations,  init the local file system is required.

```
fs.init(bytes,type).then(onSuccess, onError)
```
@bytes Number 
@type storage type: window.TEMPORARY(default) or window.PERSISTENT
Eg.
```
fs.init(10*1024).then(filesystem => {
	//do someting
}, onError)
```

When it is succeed, real file system object whill passed in the onSuccess as the first argument.


## Directory

* create directory

```
fs.mkdir(path).then(dirEntry => {
	//do someting
}, onError)
```
@path String, Eg. '/notes/today/'

**If parent dir non-exists, it will try to create parent dir firstly.**
    
* remove directory

```
fs.rmdir(path).then(onSuccess, onError)
```
@path String


If given path has sub-dir or files, option recursive should be true. Or it trigger error.

```
fs.rmdir(path, { recursive:true })
```
* List entries of path
```
fs.list(path).then(entries => {
	entries.forEach(entry=>{
    	console.log(entry.fullPath)
    })
}, onError)
```

@path String
## File

* create file & write to file

```
fs.writeFile(path, data).then(onSuccess, onError)
```
@path String

@data String

* remove file

```
fs.rmFile(path).then(onSuccess, onError)
```
@path String
* Read file content
```
fs.readFile(path).then(content => {
	console.log(content)
}, onError)
```
@path String
* Append to file

```
fs.append(path, data).then(onSuccess, onError)
```
@path String

@data String


## Other
* Whether path exists

```
fs.existsPath(path).then(exists => {
	exists ? console.log('exists'）: console.log('not exists')
}, onError)
```

@path String


* Whether file system ready

```
fs.isReady()
```

If fs.init has been called and resolved without error, then fs should be ready. This means the function returns true at this moment. 





