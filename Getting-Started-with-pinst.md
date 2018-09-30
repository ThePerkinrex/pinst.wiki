## Index
- [Installation](#installation)

## Installation
### OSX
To install it, rename the binary you downloaded to `pinst` and run it. Then you can delete it.
### Linux
***You will need to have rust installed***

You will have to build pinst yourself, so download the source code, unpack it and go inside that directory. Then run `cargo build --release` (this can take some time), when it finishes you will have the binary at `$PINST_SRC/target/release/pinst`.
Then run the binary once, and then you can delete the whole source code.
### Windows
***I don't know, figure it out yourself and tell me***
Things I know you'll need to do:
 - Have rust installed (You'll have to build from source)
 - Compile pinst yourself using somethig like `cargo build --release`
 - Run the binary in `$PINST_SRC/target/release/` (I supose that it is named `pinst.exe`)
 - Add `$HOME/.pinst/` to the PATH variable