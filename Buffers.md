# Buffers

## Summary
Buffers are really interesting, and understanding them makes your childhood spent staying at a buffering video make so much more sense. A buffer has a predefined size and it is 'filled' with bytes of data until it reaches that limit. At that point the data is processed into, well whatever it should be processed into. The official Node.js docs say this: 
> ... mechanism for reading or manipulating streams of bindary data. The Buffer class was introduced as part of the Node.js API to make it possible to interact with octet streams in the context of things like TCP streams and file system operations.
Interacting with buffers can be challenging as you will need to know exactly what is contained within the buffer. If it is an image, video, or audio it is likely that the very first buffer or two of information contains the 'blueprint' for how to process the rest of the data that is to follow.

As a small notes - buffers in JS are arrays.

### Resources
- [Node Buffer Basics](https://medium.freecodecamp.org/do-you-want-a-better-understanding-of-buffer-in-node-js-check-this-out-2e29de2968e8)
- [Node Buffer API Docs](https://nodejs.org/api/buffer.html)
- [Endian and Little Endian](https://www.youtube.com/watch?v=B50mNoVw21k)
- [ASCII Chart](https://ascii.cl/)
- BMP Spec - [Full](https://en.wikipedia.org/wiki/BMP_file_format) - [Simplified](http://www.dragonwins.com/domains/getteched/bmp/bmpfileformat.htm) - [PDF](http://www.di.unito.it/~marcog/SM/BMPformat-Wiki.pdf)