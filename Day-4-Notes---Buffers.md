# Day 4 Notes - Buffers

Decimal - base 10 - 0-9
Binary - base 2 - 0-1
Hexidecimal - base 16 - 0-F

{}{}{}{}{}{}{}{} - a Byte
        {}{}{}{} - a Nibble (Anything that isn't a Bit and is an incomplete Byte)
              {} - a Bit (Binary Digit

Big Endian - Starting from the big end
Little Endian - Starting from the little end
This is actually named from the Gulliver's Travels story of the civil war fought over the which end to crack an egg. There isn't a correct answer and it is just important to know what your OS writes to memory using.

There are many different character sets. ASCII is one of them, UNICODE 8 and 16 are others. For complex languages they are called 2byte languages as more storage is needed.

To check your systems endian
```
const os = require('os');
console.log(os.endianness());
```

function to show binary counting:
```
for(let i = 0; i<9;  i++) {
  console.log( i.toString(2).padStart(4,0) );
}
```

Make a buffer

```
let buffer = Buffer.from('Brent is bald!')
console.log(buffer);
```

```
let stringifyBuffer = buffer => {
  let str = '';
  for (let char of buffer) {
    console.log({char});
    str += String.fromCharCode(char);
  }
  return str;
};

console.log(stringifyBuffer(buffer));
```

When modifying a buffer the number references the ASCII, and the 0x<number> references the Hexidecimal.