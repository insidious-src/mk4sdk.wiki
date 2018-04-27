## Usage ##

1. Clone the repository
2. Copy **filesys.dat** (MK4 root directory) next to **mk4s.exe**
3. Run the batch file **begin.bat**
- it will decompile **filesys.dat** into 799 files (sounds, 3d geometry and textures) inside the **RAW** folder
4. Run **continue.bat**
- convert all **known** files to editable formats (bmp, rax, wav)

Currently you have the ability to change **textures**, **audio files** and **3D models** (with alter3D).

## Important ##

- you **MUST NOT** alter the directory structure!!!
- pixels with RGB=0,0,0 are **transparent**

## Commands ##
```
mk4s decompile
```
decompiles the DAT file.


```
mk4s compile
```
compiles the DAT file from 01Vs, ESFs, XXXs.


```
mk4s bmp2gfx <file>.bmp
```
converts from BMP to GFX. Only 256*256 TrueColor BMPs are supported!


```
mk4s gfx2bmp <file>.gfx [noview]
```
converts from GFX to BMP. If 'noview' then no graphics is drawn when converting. Faster.

## Files ##
- GFX - compressed (RLE-like) 256*256 15bit texture file. Can be converted to BMP.
- GEO - geometry file. Can be converted to OBJ and viewed in 3D Exploration.
- ESF - not converted to WAV sounds. Koming soon.
- MISC\r002 - possibly the movements file.
- MISC\r001 - ???
- MISC\r791.tga - 2D font.
- BMP - converted from GFX textures. View them in any Graphics Viewer/Editor.