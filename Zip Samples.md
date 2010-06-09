# How to use SharpZipLib to work with Zip files

These samples try to cover the range of situations you will encounter.
You may need to combine parts of each sample for your situation.

# Create a Zip with full control over contents

This sample illustrates many aspects: multiple entries, entry name correction, passwords and encryption options, and Zip64 format issues.
While this example is purely disk files, scroll down where other inputs and outputs such as memory stream are covered.

    
    using ICSharpCode.SharpZipLib.Core;
    using ICSharpCode.SharpZipLib.Zip;
    
    // Compresses the supplied list of disk files, and creates a zip file on disk named as outPathname.
    //
    public void CreateSample(string outPathname, string password, List<String> contents) {
    
    	FileStream fsOut = File.Create(outPathname);
    	ZipOutputStream zipStream = new ZipOutputStream(fsOut);
    
    	zipStream.SetLevel(3); //0-9, 9 being the highest level of compression
    
    	zipStream.Password = password;	// optional. Null is the same as not setting.
    
    	foreach (string filename in contents) {
    
    		string entryName = StrippedFilename(filename);
    		ZipEntry newEntry = new ZipEntry(entryName);
    		newEntry.DateTime = DateTime.Now;
    
    		// Specifying the AESKeySize triggers AES encryption. Allowable values are 0 (off), 128 or 256.
    		//newEntry.AESKeySize = 256;
    
    		// To permit the zip to be unpacked by built-in extractor in WinXP and Server2003, and other older code,
    		// you need to do one of the following: Specify UseZip64.Off, or set the Size.
    		// If the file may be bigger than 4GB, or you do not need WinXP built-in compatibility, you do not need either.
    		//zipStream.UseZip64 = UseZip64.Off;
    		//newEntry.Size = the file size;
    
    		zipStream.PutNextEntry(newEntry);
    
    		// Zip the file in buffered chunks
    		// the "using" will close the stream even if an exception occurs
    		byte[ ] buffer = new byte[4096];
    		using (FileStream streamReader = File.OpenRead(filename)) {
    			StreamUtils.Copy(streamReader, zipStream, buffer);
    		}
    		zipStream.CloseEntry();
    	}
    	zipStream.IsStreamOwner = true;	// Makes the Close also Close the underlying stream
    	zipStream.Close();
    }
    // Remove drive from name eg "C:\temp\file.txt" -> "temp\file.txt"
    // Many utilities object to presence of disk in path.
    private string StrippedFilename(string filename) {
    	string pathroot = Path.GetPathRoot(filename);
    	return filename.Substring(pathroot.Length);
    	// you can transform the filename as desired here.
    }


#  Create a Zip to a memory stream or byte array

This sample concentrates on the differences for this purpose, and omits multiple entries, passwords, etc. See the code sample above for various options.

    
    // Compresses the supplied memory stream, naming it as zipEntryName, into a zip,
    // which is returned as a memory stream or a byte array.
    //
    public MemoryStream CreateToMemoryStream(MemoryStream memStreamIn, string zipEntryName) {
    
    	MemoryStream outputMemStream = new MemoryStream();
    	ZipOutputStream zipStream = new ZipOutputStream(outputMemStream);
    
    	zipStream.SetLevel(3); //0-9, 9 being the highest level of compression
    
    	ZipEntry newEntry = new ZipEntry(zipEntryName);
    	newEntry.DateTime = DateTime.Now;
    
    	zipStream.PutNextEntry(newEntry);
    
    	StreamUtils.Copy(memStreamIn, zipStream, new byte[4096]);
    	zipStream.CloseEntry();
    
    	zipStream.IsStreamOwner = false;	// False stops the Close also Closing the underlying stream.
    	zipStream.Close();			// Must finish the ZipOutputStream before using outputMemStream.
    	return outputMemStream;
    
    	// Alternative outputs:
    	// ToArray is the cleaner and easiest to use correctly with the penalty of duplicating allocated memory.
    	byte[] byteArrayOut = outputMemStream.ToArray();
    
    	// GetBuffer returns a raw buffer raw and so you need to account for the true length yourself.
    	byte[] byteArrayOut = outputMemStream.GetBuffer();
    	long len = outputMemStream.Length;
    }



# Unpack a Zip with full control over the operation

This sample illustrates many aspects: skipping directory entries, controlling the folder where the output is placed, passwords, exception handling, closing disk files, and efficient use of memory.
While this example is purely disk files, scroll down where other inputs and outputs such as memory stream are covered.

    
    public void ExtractZipFile(string archiveFilenameIn, string password, string outFolder) {
    	ZipFile zf = null;
    	try {
    		FileStream fs = File.OpenRead(archiveFilenameIn);
    		zf = new ZipFile(fs);
    		if (!String.IsNullOrEmpty(password)) {
    			zf.Password = password;		// AES encrypted entries are handled automatically
    		}
    		foreach (ZipEntry zipEntry in zf) {
    			if (!zipEntry.IsFile) {
    				continue;			// Ignore directories
    			}
    			String entryFileName = zipEntry.Name;
    			// to remove the folder from the entry:- entryFileName = Path.GetFileName(entryFileName);
    			// Optionally match entrynames against a selection list here to skip as desired.
    			// The unpacked length is available in the zipEntry.Size property.
    
    			byte[] buffer = new byte[4096];
    			Stream zipStream = zf.GetInputStream(zipEntry);
    
    			String fullZipToPath = Path.Combine(outFolder, entryFileName);
    			// Unzip file in buffered chunks. This is just as fast as unpacking to a buffer the full size
    			// of the file, but does not waste memory.
    			// The "using" will close the stream even if an exception occurs.
    			using (FileStream streamWriter = File.Create(fullZipToPath)) {
    				StreamUtils.Copy(zipStream, streamWriter, buffer);
    			}
    		}
    	} finally {
    		if (zf != null) {
    			zf.IsStreamOwner = true; // Makes close also shut the underlying stream
    			zf.Close(); // Ensure we release resources
    		}
    	}
    }
    

