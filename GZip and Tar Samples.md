**How to use SharpZipLib to work with GZip and Tar files**

GZip and Tar files are commonly encountered together.
These samples cover handling them both individually and combined.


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




#  Simple full extract from a Tar

A Unix Tar is essentially a simple concatenation of multiple files.
If you only need to extract all the contents of the tar to a folder path with no conditionals or name transformations,
this easy example may be all you need.

    
    using System;
    using System.IO;
    using ICSharpCode.SharpZipLib.Tar;
    
    public void TestExtractTar(string tarFileName, string targetDir) {
    
    	using (Stream fs = new FileStream(tarFileName, FileMode.Open)) {
    		TarArchive tarArchive = TarArchive.CreateInputTarArchive(fs);
    		tarArchive.ExtractContents(targetDir);
    		tarArchive.Close();
    	}
    }





#  Extract from a Tar with full control

By contrast with the sample above, this sample traverses through the tar, one entry at a time, extracting
the contents to the nominated folder and allowing for skipping or renaming of individual entries.

    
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





#  Extract from a TGZ (.tar.gz) - simple mode

A Unix TGZ performs the equivalent of a Zip archive in Windows, providing concatenation of multiple files (tar) with compression (gzip). 

    
    C#
    using ICSharpCode.SharpZipLib.GZip;
    using ICSharpCode.SharpZipLib.Tar;
    
    // example: ExtractTGZ(@"c:\temp\test.tar.gz", @"C:\DestinationFolder")
    
    public void ExtractTGZ(String gzArchiveName, String destFolder) {
    
    	Stream inStream = File.OpenRead(gzArchiveName);
    	Stream gzipStream = new GZipInputStream(inStream);
    
    	TarArchive tarFile = TarArchive.CreateInputTarArchive(gzipStream);
    	tarFile.ExtractContents(destFolder);
    
    	gzipStream.Close();
    	inStream.Close();
    }


    
    VB
    Imports ICSharpCode.SharpZipLib.GZip
    Imports ICSharpCode.SharpZipLib.Tar
    
    ' for example: 	ExtractTGZ("c:\temp\test.tar.gz", "C:\DestinationFolder")
    
    Public Sub ExtractTGZ(ByVal gzArchiveName As String, ByVal destFolder As String)
    
    	Dim inStream As Stream = File.OpenRead(gzArchiveName)
    	Dim gzipStream As Stream = New GZipInputStream(inStream)
    
    	Dim tarFile As TarArchive = TarArchive.CreateInputTarArchive(gzipStream)
    	tarFile.ExtractContents(destFolder)
    
    	gzipStream.Close()
    	inStream.Close()
    End Sub


# Create a TGZ (.tar.gz)

This shows how to create a tar archive and gzip that at the same time.
This example recurses down a directory structure adding all the files.

    
    // Calling example
    	CreateTarGZ(@"c:\temp\gzip-test.tar.gz", @"c:\data");
    
    
    private void CreateTarGZ(string tgzFilename, string sourceDirectory) {
    
    	Stream outStream = File.Create(tgzFilename);
    	Stream gzoStream = new GZipOutputStream(outStream);
    	TarArchive tarArchive = TarArchive.CreateOutputTarArchive(gzoStream);
    
    	// Note that the RootPath is currently case sensitive and must be forward slashes e.g. "c:/temp";
    	// This is scheduled for fix in next release
    	tarArchive.RootPath = sourceDirectory.Replace('\\', '/');
    	if (!tarArchive.RootPath.EndsWith("/"))
    		tarArchive.RootPath += "/";		// Otherwise each entry's folder path starts with a "/"
    
    	AddDirectoryFilesToTar(tarArchive, sourceDirectory, true);
    
    	tarArchive.Close();
    }
    private void AddDirectoryFilesToTar(TarArchive tarArchive, string sourceDirectory, bool recurse) {
    	string[] filenames = Directory.GetFiles(sourceDirectory);
    	foreach (string filename in filenames) {
    		TarEntry tarEntry = TarEntry.CreateEntryFromFile(filename);
    		tarArchive.WriteEntry(tarEntry, true);
    	}
    
    	if (recurse) {
    		string[] directories = Directory.GetDirectories(sourceDirectory);
    		foreach (string directory in directories)
    			AddDirectoryFilesToTar(tarArchive, directory, recurse);
    	}
    }

