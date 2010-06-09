How to use SharpZipLib to work with Zip files

# Create a Zip from a list of contents
    
    using ICSharpCode.SharpZipLib.Core;
    using ICSharpCode.SharpZipLib.Zip;
    
    public void CreateSample(string outPathname, string password, List<String> contents) {
    
    	FileStream fsOut = File.Create(outPathname);
    	ZipOutputStream zipStream = new ZipOutputStream(fsOut);
    
    	zipStream.SetLevel(3); //0-9, 9 being the highest level of compression
    
    	zipStream.Password = password;	// optional
    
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
    
    		// unzip file in buffered chunks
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
    }
    

