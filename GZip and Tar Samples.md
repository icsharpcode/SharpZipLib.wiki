**How to use SharpZipLib to work with GZip and Tar files**

GZip and Tar files are commonly encountered together.
These sample cover handling them both individually and combined.


# Extract the file within a GZip

Straightforward example showing how to extract the contents of a gzip.

    
    using System;
    using System.IO;
    using ICSharpCode.SharpZipLib.Core;
    using ICSharpCode.SharpZipLib.GZip;
    
    // Extracts the file contained within a GZip to the target dir.
    // A GZip can contain only one file, which by default is named the same as the GZip except
    // without the extension.
    //
    public void ExtractGZipSample(string gzipFileName, string targetDir) {
    
    	byte[ ] dataBuffer = new byte[4096];
    
    	using (System.IO.Stream fs = new FileStream(gzipFileName, FileMode.Open, FileAccess.Read)) {
    		using (GZipInputStream gzipStream = new GZipInputStream(fs)) {
    
    			// Change this to your needs
    			string fnOut = Path.Combine(targetDir, Path.GetFileNameWithoutExtension(gzipFileName));
    
    			using (FileStream fsOut = File.Create(fnOut)) {
    				StreamUtils.Copy(gzipStream, fsOut, dataBuffer);
    			}
    		}
    	}
    }




#  Extracts the files contained within a Tar

A Unix Tar is essentially a simple concatenation of multiples file. This sample traverses through the tar, extracting
the contents to the nominated folder.

    
    using System;
    using System.IO;
    using ICSharpCode.SharpZipLib.Tar;
    
    // Iterates through each file entry within the supplied tar,
    // extracting them to the nominated folder.
    //
    public void ExtractTarByEntry(string tarFileName, string targetDir) {
    
    	using (FileStream fsIn = new FileStream(tarFileName, FileMode.Open, FileAccess.Read)) {
    
    		// The TarInputStream reads a UNIX tar archive as an InputStream.
    		//
    		TarInputStream tarIn = new TarInputStream(fsIn);
    
    		TarEntry tarEntry;
    
    		while ((tarEntry = tarIn.GetNextEntry()) != null) {
    
    			if (tarEntry.IsDirectory) {
    				continue;
    			}
    			// Converts the unix forward slashes in the filenames to windows backslashes
    			//
    			string name = tarEntry.Name.Replace('/', Path.DirectorySeparatorChar);
    
    			// Apply further name transformations here as necessary
    			string outName = Path.Combine(targetDir, name);
    
    			string directoryName = Path.GetDirectoryName(outName);
    			Directory.CreateDirectory(directoryName);
    
    			FileStream outStr = new FileStream(outName, FileMode.Create);
    			tarIn.CopyEntryContents(outStr);
    			outStr.Close();
    		}
    		tarIn.Close();
    	}
    }
    

