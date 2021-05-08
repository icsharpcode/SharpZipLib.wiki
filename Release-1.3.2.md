Another minor release, containing security fixes and smaller bugfixes.  
Additionally, this version will have an additional target framework, .NET Standard 2.1, which will see some speed improvements when
used in newer versions of .NET (Core), mainly in Bzip2.

## Features
* __[[#611](https://github.com/icsharpcode/SharpZipLib/pull/611)] Bzip input stream simple vectorization__ by [_Konrad Kruczyński_](https://github.com/konrad-kruczynski)
* __[[#351](https://github.com/icsharpcode/SharpZipLib/pull/351)] Add support for Filename field in GZip__ by [_nils måsén_](https://github.com/piksel)

## Smaller fixes and optimizations
* __[[#579](https://github.com/icsharpcode/SharpZipLib/pull/579)] Implement very simple ReadAsync in ZipAESStream__ by [_Richard Webb_](https://github.com/Numpsy)
* __[[#587](https://github.com/icsharpcode/SharpZipLib/pull/587)] Remove supported method checks from ZipEntry.CompressionMethod setter__ by [_Richard Webb_](https://github.com/Numpsy)
* __[[#593](https://github.com/icsharpcode/SharpZipLib/pull/593)] Simplify DropPathRoot and fix out of bounds issue__ by [_nils måsén_](https://github.com/piksel)
* __[[#575](https://github.com/icsharpcode/SharpZipLib/pull/575)] Replace uses of new T[0] with Array.Empty&lt;T&gt;__ by [_Richard Webb_](https://github.com/Numpsy)
* __[[#583](https://github.com/icsharpcode/SharpZipLib/pull/583)] Restore entry times on FastZip extract__ by [_nils måsén_](https://github.com/piksel)
* __[[#517](https://github.com/icsharpcode/SharpZipLib/pull/517)] Throw exception on Store+Descriptor entries__ by [_nils måsén_](https://github.com/piksel)
* __[[#578](https://github.com/icsharpcode/SharpZipLib/pull/578)] Fix typos in the StreamDecodingException doc comments__ by [_Richard Webb_](https://github.com/Numpsy)
* __[[#577](https://github.com/icsharpcode/SharpZipLib/pull/577)] Throw ZipException in ZipAESStream instead of generic Exception__ by [_Richard Webb_](https://github.com/Numpsy)
* __[[#510](https://github.com/icsharpcode/SharpZipLib/pull/510)] Build the test bootstrapper app as netcoreapp3.1 instead of netcoreapp2.0__ by [_Richard Webb_](https://github.com/Numpsy)
* __[[#546](https://github.com/icsharpcode/SharpZipLib/pull/546)] Make pure private functions static__ by [_Richard Webb_](https://github.com/Numpsy)
* __[[#554](https://github.com/icsharpcode/SharpZipLib/pull/554)] Skip CRC calculation for AES zip entries__ by [_nils måsén_](https://github.com/piksel)
* __[[#605](https://github.com/icsharpcode/SharpZipLib/pull/605)] Suppress CA1707 warnings in the Constants classes__ by [_Richard Webb_](https://github.com/Numpsy)
* __[[#549](https://github.com/icsharpcode/SharpZipLib/pull/549)] Add .NET Standard 2.1 target framework__ by [_Cédric Luthi_](https://github.com/0xced)

## Other changes (not related to library code)
* __[[#586](https://github.com/icsharpcode/SharpZipLib/pull/586)] Convert VB sample projects to PackageReference format__ by [_Richard Webb_](https://github.com/Numpsy)
* __[[#533](https://github.com/icsharpcode/SharpZipLib/pull/533)] Convert the C# sample projects to PackageReference format__ by [_Richard Webb_](https://github.com/Numpsy)
* __[[#457](https://github.com/icsharpcode/SharpZipLib/pull/457)] add basic async unit tests for the inflator/deflator streams__ by [_Richard Webb_](https://github.com/Numpsy)
* __[[#588](https://github.com/icsharpcode/SharpZipLib/pull/588)] Add a simple async read test for ZipFile__ by [_Richard Webb_](https://github.com/Numpsy)
* __[[#621](https://github.com/icsharpcode/SharpZipLib/pull/621)] unify PR/push CI build actions__ by [_nils måsén_](https://github.com/piksel)
* __[[#616](https://github.com/icsharpcode/SharpZipLib/pull/616)] Change the build status badge to reference github actions__ by [_Richard Webb_](https://github.com/Numpsy)
* __[[#603](https://github.com/icsharpcode/SharpZipLib/pull/603)] pass CreateZip tests that are within time tolerance__ by [_nils måsén_](https://github.com/piksel)
* __[[#602](https://github.com/icsharpcode/SharpZipLib/pull/602)] Update test/coverage packages and push to codecov__ by [_nils måsén_](https://github.com/piksel)
* __[[#601](https://github.com/icsharpcode/SharpZipLib/pull/601)] pass tests that are within time tolerance__ by [_nils måsén_](https://github.com/piksel)
* __[[#599](https://github.com/icsharpcode/SharpZipLib/pull/599)] Use net46 as CI target framework for windows tests__ by [_nils måsén_](https://github.com/piksel)
* __[[#594](https://github.com/icsharpcode/SharpZipLib/pull/594)] Remove the local nuget.config files from the test projects__ by [_Richard Webb_](https://github.com/Numpsy)
* __[[#553](https://github.com/icsharpcode/SharpZipLib/pull/553)] Remove broken codacy integration__ by [_nils måsén_](https://github.com/piksel)
* __[[#542](https://github.com/icsharpcode/SharpZipLib/pull/542)] Build and publish documentation on release__ by [_nils måsén_](https://github.com/piksel)


