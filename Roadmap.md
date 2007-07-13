Post 0.85

* Tidy up builds. Complete incorporation of SVN version info. Switch to using MSBuild and .NET 2.0
* Complete refactoring of encryption code for Zip files
* Rework so CF/WINCE can use encryption
* Fix any existing and new bugs from the release

Done

* Remove support for absolute paths in Zip handling

Longer term

* What features should v1.0 have?
* Are the current features enough? Should it do more?

Features to consider adding

* Complete unicode string extensions once detail is finalised
* Deflate64
* Better examples esp in memory zip handling plus cleaning up buffer use in current samples
* VB Samples are particularly sad at the moment.
* SFX for zip files (There is already a working sample)
* Possibly add LZW decompression
* LZMA compression (7Zip)
* LZO compression
* Strong encryption: WinZip style AES encryption, and PKZIP also.
* PPMD support (WinZIP PPMD)
