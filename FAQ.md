Frequently Asked Questions
Enter a topic name to show or a new topic name to create; then press Enter
Summary: A FAQ for the Sharp Zip compression library home page
08.11.2006 01:18:54 - jfreilly
SharpZipLib compression library

###  FAQs 

**What formats does SharpZipLib support?**{BR}
Sharpzip supports Zip files using both stored and deflate compression methods and also supports old (PKZIP 2.0) style encryption, tar with GNU long filename extensions, gzip, zlib and raw deflate, as well as BZip2.

Zip64 is supported while Deflate64 is not yet supported.

**Can I use SharpZipLib in my commercial application?**{BR}
Yes you can, there is an exception in the licensing terms that allows linking #Zip with any application. The source code to #Zip is however still GPLed and so any changes to the source code you make must be made available to everyone.

**How do I compress/decompress files in memory?**{BR}
Use a memory stream when creating the Zip stream!
`{{
   MemoryStream outputMemStream = new MemoryStream(); 
   ZipOutputStream zipOutput = new ZipOutputStream(outputMemStream); 
   // Use zipOutput stream as normal
`}}
You can get the resulting data with memory stream methods ToArray or GetBuffer.

ToArray is the cleaner and easiest to use correctly with the penalty of duplicating allocated memory. GetBuffer returns a raw buffer raw and so you need to account for the true length yourself.

See the framework class library help for more information.

**Windows XP explorer doesnt show my files, whats wrong?**{BR}
To allow the windows built in Zip handling to show details in a Zip file the entries must use relative paths. A relative path should start with a name like example.txt or subdir/a.dat.

The other cause of problems is Zip64 extensions which allow a very large number of files and very large files to be compressed.  However XP doesnt understand Zip64 and will complain.

Within the library when creating entries try to ensure that the size of entries is set before they are added to the archive.  This ensures the correct format is used.  If you cant do this then a fallback is the UseZip64 property which can be used to turn this off.  The downside is that if a large file is encountered then archive creation will fail.

**How can I create a Zip file without folders?**{BR}
Remove the path portion of the filename used to create a ZipEntry before it is added to a ZipOutputStream

`{{ZipEntry entry = new ZipEntry(Path.GetFileName(fullPath));`}}

**My decompressed files are invalid whats wrong?**{BR}
When reading from streams you should keep reading until the end of the stream has been reached. Do not assume that because you provide a buffer big enough that it will be filled in a single read. When a read returns 0 the end of the stream has been reached.
`{{
   StreamUtils.Copy(sourceStream, destinationStream, new byte&#0091;2048&#0093);
`}}

**How do I process a large file without using lots of memory?**{BR}
Using code similar to that shown below will do the job.
`{{
   StreamUtils.Copy(sourceStream, destinationStream, new byte&#0091;2048&#0093);
`}}

**I get an exception Wrong Local Header Signature what is wrong?**{BR}
The exception is thrown when trying to read a local file entry header and the expected signature isnt found. The file may actually be corrupt but check the version of SharpZip you are using as many fixes have been made in this area.

**How to use ZLib style compression?**{BR}
Use InflaterInputStream and DeflaterOutputStream classes. The classes Inflater and Deflater are not recommended as they are very low level.

**I am using a French (Japanese, Greek, ...) version of windows how do I create Zip files with accents or non ASCII characters?**{BR}
This should happen automatically in most cases. The key is to set the appropriate code page via the property ZipConstants.DefaultCodePage before compressing or decompressing any files. For many European countries code page 850 will work fine.

**Can I create TAR entries with long filenames?**{BR}
Yes, the library supports GNU extensions that allow long filenames. This happens automatically when a long name is detected.

**How do I add an empty folder to a Zip file?**{BR}

Create an entry whose name has a trailing slash ('/') character and add it to the Zip file.
`{{
   ZipOutputStream zipStream = new ZipOutputStream(File.Create("demo.zip"));
   ZipEntry zipEntry = new ZipEntry("emptyFolder/");
   zipStream.PutNextEntry(zipEntry);
   ... 
`}}

**Can I do Zip64 with #Zip?**{BR}
Yes SharpZipLib handles Zip64 extensions. NOTE that XP's built in compression does not however handle this currently.

**When I try to run my program I am getting a file load exception "The located assembly's manifest definition with the name 'ICSharpCode.SharpZipLib' does not match the assembly reference" whats that all about?**{BR}
The version of sharp zip found doesnt match the version your program was compiled against. The quick fix is to recompile with the latest version of the library. Alternatively you can alter the configuration for the application, see the microsoft help on how to do this.

**I get a header checksum exception thrown when trying to inflate data.  Any tips?**{BR}
Rather than
`{{new InflaterInputStream(stream);`}}
try
`{{new InflaterInputStream(stream, new Inflater(true));`}}

The first form does gzip the second does deflate.



### Some handy non FAQ information (Zip file formats)

InfoZips application note (older but has lots of extra information)

http://www.info-zip.org/pub/infozip/doc/appnote-iz-latest.zip

PKWares application note.

http://www.pkware.com/company/standards/appnote/

Sharp Zip compression library home page
08.11.2006 01:18:54 - jfreilly
Back to the #ziplib wiki homepage
