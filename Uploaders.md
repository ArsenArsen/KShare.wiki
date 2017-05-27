# Uploaders
Uploaders are the way to send images to image hosts (obvious enough?)

There is a set of default uploaders, two, to be exact.
## Default uploaders:
### imgur
Uploads your image to imgur. Simple? 😄
### clipboard
Copies your image to clipboard. Simpler? 😄

## Custom uploaders
Placed into `CONFIG PATH/KShare/uploaders`  
Eg: `$HOME/.config/KShare/uploaders`  
All uploaders have to be `.uploader` files!  
Custom uploaders can be added, and are made with JSON, and follow this template:
```
{
 "name": "", // String, required
 "desc": "", // String, optional
 "method": "", // String, default: "POST", for now, just POST. Request more, please
 "target": "", // URL, required
 "format": "", // String, default: "json", can be `x-www-form-urlencoded` or `json` for now. Setting to `PLAIN` will make the body ignored and only the image sent.
 "imageformat": "", // String, required, `base64` for base64 of PNG or GIF, `base64(NONANIMATED+ANIMATED)` for base64 of given formats, or `NONANIMATED+ANIMATED` for plain values of given 
 "body": {}, // A JSON object, where one of the nodes can be a string in the format `/ANYTHING/`. In `ANYTHING`, `%contenttype` is replaced with the image type and `%imagedata` is replaced with the image encoded with `imageformat`
 "return": "" // Return pathspec. `|` copies the entire body, `.path.to.node` copies the value of the node. The dot IS IMPORTANT. Without it, nothing happens. If one of the nodes is not a string, the string is copied, if one is an object, recursion continues, if one is null, nothing is copied, otherwise the node is JSON stringified. 
}
```