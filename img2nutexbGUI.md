# img2nutexbGUI

This python file uses jam1garner's [nutexb](https://github.com/jam1garner/nutexb) and [img2nutexb](https://github.com/jam1garner/img2nutexb) repos to quickly convert multiple images at once to nutexb files

# nutexb_cli
The README can be found [here](https://github.com/CSharpM7/SharpSmashSuite/tree/main/img2nutexbGUI/nutexb_cli), but using this will help properly convert dds files. With img2nutexb, files are converted to a dds format with a large filesize. This alternative method should convert dds files to their intended format based on the image. The caveat is you'll have to build the nutexb library from source...which isn't so hard if you know what to do. Make sure you have rustup on your local machine, and then run `cargo build` to create the `nutexb_cli.exe` program.