Minor release, mainly to address the incorrect file version of v1.3.0, but also contains some security fixes and performance improvements.

## Highlights

- Correct `FileVersion` and `AssemblyVersion`  
- Security fixes for `ZipFile` and `Zip*Stream`s  
- Improved CRC32 performance
- BZip2 compression support for Zip files

## Features

* __[[#355](https://github.com/icsharpcode/SharpZipLib/pull/355)] Wire up BZip2 compression support for Zip files__ by [_Richard Webb_](https://github.com/Numpsy)

## Fixes

* __[[#475](https://github.com/icsharpcode/SharpZipLib/pull/475)] Fix updating zips with descriptor entries__ by [_Richard Webb_](https://github.com/Numpsy) & [_nils måsén_](https://github.com/piksel)
* __[[#516](https://github.com/icsharpcode/SharpZipLib/pull/516)] Improve CRC32 performance__ by [_Nelson Gomez_](https://github.com/nsgomez)
* __[[#538](https://github.com/icsharpcode/SharpZipLib/pull/538)] Use RNGCryptoServiceProvider for crypto headers__ by [_nils måsén_](https://github.com/piksel)
* __[[#539](https://github.com/icsharpcode/SharpZipLib/pull/539)] Use securely generated random temporary file names__ by [_nils måsén_](https://github.com/piksel)
* __[[#509](https://github.com/icsharpcode/SharpZipLib/pull/509)] Make PutNextEntry throw if the entry is AES and no password has been set__ by [_Richard Webb_](https://github.com/Numpsy)

## Other changes (not related to library code)
* __[[#541](https://github.com/icsharpcode/SharpZipLib/pull/541)] Update csproj for new release__ by [_nils måsén_](https://github.com/piksel)
* __[[#530](https://github.com/icsharpcode/SharpZipLib/pull/530)] Fix Codacy Workflows__ by [_nils måsén_](https://github.com/piksel)
* __[[#529](https://github.com/icsharpcode/SharpZipLib/pull/529)] Add release workflow__ by [_nils måsén_](https://github.com/piksel)
* __[[#511](https://github.com/icsharpcode/SharpZipLib/pull/511)] Move the 7zip helper functions into their own class for easier reuse__ by [_Richard Webb_](https://github.com/Numpsy)
* __[[#525](https://github.com/icsharpcode/SharpZipLib/pull/525)] Update the sample projects to use the v1.3 release__ by [_Richard Webb_](https://github.com/Numpsy)
* __[[#522](https://github.com/icsharpcode/SharpZipLib/pull/522)] Use PackageIcon instead of PackageIconUrl in csproj__ by [_nils måsén_](https://github.com/piksel)
* __[[#523](https://github.com/icsharpcode/SharpZipLib/pull/523)] Fix Codacy workflows__ by [_nils måsén_](https://github.com/piksel)