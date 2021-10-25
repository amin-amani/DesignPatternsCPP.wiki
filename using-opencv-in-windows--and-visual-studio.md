set configuration to X64

go to project properties -> vc++ directories -> include directories 

C:\opencv\build\include;

go to project properties -> vc++ directories -> Library Directories

C:\opencv\build\x64\vc15\lib

go to project properties -> linker -> input -> Aditioanl Dependencies

opencv_world454d.lib

add   C:\opencv\build\x64\vc15\bin as dll path tosystem properties


link:

https://subwaymatch.medium.com/adding-opencv-4-2-0-to-visual-studio-2019-project-in-windows-using-pre-built-binaries-93a851ed6141
