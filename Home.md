# OARConvWin
## Overview
- [OARConverter](https://polaris.star-dust.jp/pukiwiki/?OARConverter) with Windows UI
- This software was developed by [Fumi Iseki](https://polaris.star-dust.jp/pukiwiki/?Fumi.Hax), [Austin Tate](http://www.aiai.ed.ac.uk/~bat/]), Daichi Mizumaki and Kohe Suzuki
  - Blog of introductions by Austin: 
     - https://blog.inf.ed.ac.uk/atate/2024/06/10/oar-converter/
     - http://blog.inf.ed.ac.uk/atate/2015/10/24/opensim-oar-convert-to-unity-scene-with-windows-interface/

- Please see also [OARConvWin (star-dust.jp wiki)](https://polaris.star-dust.jp/pukiwiki/?OARConvWin) for more details.  
## Version
#### v1.8.x
- **v1.8.6** Latest Version (1/March/2026)
  - [OARConvWin-1.8.6.zip](https://github.com/MTSGJ/oarconv/releases/download/v1.8.6/OARConvWin-1.8.6.zip)
  - change default settings for OARConvWin
  - support URP of Unity
  - fix a bug for SetLocationByParameter of Unity
- v1.8.5
  - support Unity6.3 and UE5.7
  - this version has a bug for SetLocationByParameter of Unity
- v1.8.4
  - fix texture path.
  - fix bug of tar for long file name.
  - change output format for UE5.
- v1.8.3
  - implemented a function to expand OAR file for Regions with region names that contain characters that cannot be used as file names (from v1.8.3)
  - add handling of cases where objects with and without joints are mixed
  - GLTFAutoCollider.cs v1.1.1 for Unity
  - support glTF/glb file output for Unity / UE5
  - support PNG image file
  - support UE5 Bug for glTF/glb with skeleton.
  - fixed some bugs

#### v1.7.12
- [OARConvWin-1.7.12.zip](https://blackjack.nsl.tuis.ac.jp/Download/Release/OARConvWin-1.7.12.zip)
- support joint data of DAE for Unity

#### v1.6.0
- [OARConvWin-1.6.0.zip](https://blackjack.nsl.tuis.ac.jp/Download/Release/OARConvWin-1.6.0.zip)
- output Wavefront OBJ file for UE5 / Unity

#### v1.5.0
- [OARConvWin-1.5.0.zip](https://blackjack.nsl.tuis.ac.jp/Download/Release/OARConvWin-1.5.0.zip)
- Less Texture version.
- v1.5.0 is based on oarconv-1.5.0 (match to version of OARConverter)


## Demo
#### WebGL
- http://blackjack.nsl.tuis.ac.jp/unity/TUIS_NM/  TUIS with Unity Chan
- http://blackjack.nsl.tuis.ac.jp/unity/TUIS_HW/  with Halloween Unity Chan
- http://blackjack.nsl.tuis.ac.jp/unity/TUIS_SD/ with SD Unity Chan
- http://blackjack.nsl.tuis.ac.jp/unity/TUIS_TWIN/ with Unity Chan and SD Unity Chan
- http://blackjack.nsl.tuis.ac.jp/unity/Marineville/ with ILTan (Data from [Austin Tate](http://www.aiai.ed.ac.uk/~bat/) )
- http://blackjack.nsl.tuis.ac.jp/unity/OpenVCE/ with Naka-Chan (Data from [Austin Tate](http://www.aiai.ed.ac.uk/~bat/) )
#### Youtube
- https://youtu.be/FnvDopaEv08 (v1.7.x with Joints)
- https://youtu.be/AOnfXmVD5uM (v1.6.0 for UE)
- https://youtu.be/LUhqNJHLCuM (v1.2.0)
- https://youtu.be/eOd5Vsb85q4 (v1.0.0)
#### Videos at BlackJack
- https://blackjack.nsl.tuis.ac.jp/video/OARConvWin1.6.0_UE_Demo.mp4 (v1.6.0 for UE)


<img src="https://github.com/fumihax/oarconv/assets/95947474/b5779945-fa2c-48e6-a7eb-2db346d2b670" width="25%" >


## Download
- Source Code 
  - https://github.com/JunkBox-Library/JunkBox_Libpp
  - https://github.com/JunkBox-Library/JunkBox_Win_Lib
  - https://github.com/MTSGJ/oarconv
- External Library
  - zlib: https://www.zlib.net/
  - libjpeg: https://www.ijg.org/files
  - OpenJpeg: https://github.com/uclouvain/openjpeg/releases/
  - tar32/64: https://www.madobe.net/archiver/lib/tar32.html#download
  - libpng: http://www.libpng.org/pub/png/libpng.html 
- **Binary Code**: 
  - [OARConvWin-1.8.6.zip](https://github.com/MTSGJ/oarconv/releases/download/v1.8.6/OARConvWin-1.8.6.zip)
  - [OARConvWin-1.7.12.zip](https://blackjack.nsl.tuis.ac.jp/Download/Release/OARConvWin-1.7.12.zip)
  - [OARConvWin-1.6.0.zip](https://blackjack.nsl.tuis.ac.jp/Download/Release/OARConvWin-1.6.0.zip)
  - [OARConvWin-1.5.0.zip](https://blackjack.nsl.tuis.ac.jp/Download/Release/OARConvWin-1.5.0.zip)
  - [OARConvWin-1.2.1.zip](https://blackjack.nsl.tuis.ac.jp/Download/Release/OARConvWin-1.2.1.zip)
  - Extract OARConvWin-X.Y.Z.zip, and double click the **OARConvWin-X.Y.Z.exe**
    - need DX9 Runtime: [directx_Jun2010_redist.exe](https://download.microsoft.com/download/8/4/A/84A35BF1-DAFE-4AE8-82AF-AD2AE20B6B14/directx_Jun2010_redist.exe)

## Manual
- [User's Manual](https://polaris.star-dust.jp/pukiwiki/?OARConvWin/User%27s+Manual) 

## Addresses of thanks.
- This software uses the source code and resource of OpenSim in part. see also http://opensimulator.org/
- This software uses the source code of OpenMetaverse in part. see also  https://github.com/openmetaversefoundation
- This software uses OpenJpeg command and library. see also http://www.openjpeg.org/
- This software uses zlib library. see also http://www.zlib.net/
- This software uses tar64.dll. see also https://www.madobe.net/archiver/lib/tar32.html
- This software uses libpng. see also https://daeudaeu.com/libpng/
- Thank you very much for all contributors!!


