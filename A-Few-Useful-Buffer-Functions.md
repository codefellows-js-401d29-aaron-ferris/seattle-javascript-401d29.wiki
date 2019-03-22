![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 3/21/2018

## Here are some buffer functions that may come in handy as you go on your adventures.
As you can see, most of the properties are intentionally what they sound like, and so pretty easy to use. most are like functions that already exist for other things, but please refer to documentation. Slice and splice may exist for arrays, but splice does not for Buffers. I have included a list of the documentation, condensed a bit, notified when they may need a bit of explaining.
## For full documentation on how the functions work, exactly their inputs and outputs please refer to the [node.js docs](https://nodejs.org/api/buffer.html#buffer_new_buffer_array) or [w3schools](https://www.w3schools.com/nodejs/ref_buffer.asp) 
### Properties that do what they sound like
* compare() - Compares two 
* concat() - Concatenates an array of them into one 
* copy() - can specify bytes to copy
* byteLength() - Returns the numbers of bytes Similar to length property that is also availible.
* length()
* equals() - Compares two, true or false input
* fill() - fills with what you tell it
* from() - Creates from an object (string/array/buffer)
* indexOf() - returns first instance
* includes() - returns true or false
* isBuffer()
* lastIndexOf() - looks for last idx of
* keys() - array of keys in it
* read...() - the read functions in the function specifiy how much they will read by the number, and how they will return by  BE (big endian) or LE(little endian)
* slice()
* swap...() - Swaps the byte-order size of object speicified by number
* toString()
* toJSON()
* values()
* write() - writes specified bytes. Has cousins that include BE or LE (as discussed before) and other variations that can be looked into
### Needs some headscratching
* alloc()	- Creates Buffer object of the specified length. its cousin allocUnsafe makes sure the length is not zero
* entries() - Returns an iterator of "index" "byte" pairs of a Buffer object
* isEncoding() - Checks if the Buffer object supports the specified encoding
* poolSize - Sets or returns the number of bytes used for pooling

