## RC2

### Changes
 - ZipEntry.IsUnicodeText now defaults to true
 - ZipConstants.DefaultCodePage is now called ZipStrings.CodePage (but backwards-compatible wrappers exists on ZipConstants)  
For more information, see [[ZipStrings and Unicode]]

### Fixes
 - [#253 InflaterInputStream throws 'Invalid input data' when unpacking certain files using RC1](https://github.com/icsharpcode/SharpZipLib/issues/253)
 - [#251 ZipConstants.DefaultCodePage is set as UTF-8, but the default for FileEntry.IsUnicodeText is still false](https://github.com/icsharpcode/SharpZipLib/issues/232)

## RC1

### Changes
 - Supported frameworks are now NET45 and NETSTANDARD2

### Fixes
  - [#232 SECURITY: vulnerable to zip-slip (possible remote code execution/file overwrite) ](https://github.com/icsharpcode/SharpZipLib/issues/232)
  - [#164 System.NotSupportedException when zipping more than ~4.2 gb of data to a stream that doesn't support seeking](https://github.com/icsharpcode/SharpZipLib/issues/164)
  - [#229 TestArchive hangs](https://github.com/icsharpcode/SharpZipLib/issues/229)
  - [#121 TAR in ustar format with long file names: TarEntry name is incomplete](https://github.com/icsharpcode/SharpZipLib/issues/121)
  - [#151 GZip.Compress ArgumentOutOfRangeException:bufferSize](https://github.com/icsharpcode/SharpZipLib/issues/151)
  - [#183 0 byte buffers writing 0 bytes fails CRC](https://github.com/icsharpcode/SharpZipLib/issues/183)
  - [#213 Tar does not read the same number of blocks as it wrote - causes potential socket issues](https://github.com/icsharpcode/SharpZipLib/issues/213)

## alpha2
## alpha1