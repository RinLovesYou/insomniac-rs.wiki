# TOC Files (Table of Contents)

As the name implies, this file is the table of contents for assets in the game. It informs about anything from game configs to models, all of which are stored in separate archives.

## File Structure

TOC files are ZLib compressed. The first 8 bytes are metadata

| Name        | Type        |
| ----------- | ----------- |
| Magic       | byte[4]     |
| Length      | int32       |
| Data        | byte[] (until EOF)|

`Magic` is always seen as `[175, 18, 175, 119]`

Decompressing with Rust:
```toml
[dependencies]
libflate = "*"
byteorder = "*"
```

```rust
use std::{
    fs::File,
    io::{Cursor, Read},
    path::PathBuf,
};

use byteorder::{LittleEndian, ReadBytesExt};
use libflate::zlib::Decoder;

let mut file = File::open(PathBuf::new("path/to/toc"))?;

//get the bytes of the file as an array
let mut data = Vec::new();
file.read_to_end(&mut data)?;

let mut cursor = Cursor::new(data);

let _ = cursor.read_u32::<LittleEndian>()?; //magic
let length = cursor.read_i32::<LittleEndian>()?; //length of the compressed data

let mut buf = vec![0u8; length as usize];
//write the data to the buffer
cursor.read(&mut buf)?;

let mut decoder = Decoder::new(buf.as_slice())?; //zlib decoder

let mut decompressed_toc = Vec::new();
decoder.read_to_end(&mut decompressed_toc)?;
```

## Decompressed Data
A Decompressed TOC is still binary data.

| Name        | Type        |
| ----------- | ----------- |
| Magic       | byte[4]     |
| Unknown (Possibly a Hash) | int32 |
| Length      | int32       |
| WIP | WIP |