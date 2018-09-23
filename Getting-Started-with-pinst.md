## Index
- [Installation](#installation)

## Installation
### OSX
To install it, simply add the pinst binary to your path and run `bash setup.sh` wherever you downloaded that file.  
To add something to the path on unixlike systems, go to `~/.bashrc`, `~/.bash_profile` or whatever file of the style you have installed. Then add `export PATH="path/to/your/thing:$PATH"`,  
for example if you have the pinst binary at `~/.pinst`, we would add `export PATH="~/.pinst:$PATH"`.
### Linux
***You will need to have rust installed***

You will have to build pinst yourself, so download the source code, unpack it and go inside that directory. Then run `cargo build --release` (this can take some time), when it finishes you will have the binary at `$PINST_SRC/target/release/pinst`.
You will have to add it to the path & create "~/.pinst" and also add it the path
### Windows
***I don't know, figure it out yourself and tell me***

I know you need to compile pinst yourself using rust's cargo & create a .pinst folder in your home dir