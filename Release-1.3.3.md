Another minor release, containing security fixes and smaller bugfixes. 

## Fixes:

*  __🐛 specialized tar extract traversal__ by [_nils måsén_](https://github.com/piksel)
*  __🐛 [[#635](https://github.com/icsharpcode/SharpZipLib/pull/635)]  `bzip2` use explicit feature defs for vectorized memory move__ by [_Jackson Wood_](https://github.com/modio-jackson)
*  __🐛 [[#645](https://github.com/icsharpcode/SharpZipLib/pull/645)]  `tar` create translated files in temp__ by [_nils måsén_](https://github.com/piksel)

## Smaller changes:
*  __🔨 [[#604](https://github.com/icsharpcode/SharpZipLib/pull/604)] Move the Password property from DeflaterOutputStream into ZipOutputStream__ by [_Richard Webb_](https://github.com/Numpsy)
*  __🔨 [[#625](https://github.com/icsharpcode/SharpZipLib/pull/625)] Make BZip2Constants static instead of sealed__ by [_Richard Webb_](https://github.com/Numpsy)
*  __🔨 [[#626](https://github.com/icsharpcode/SharpZipLib/pull/626)] make a couple of private functions static__ by [_Richard Webb_](https://github.com/Numpsy)

## Other changes (not related to library code):

*  __📚 [[#648](https://github.com/icsharpcode/SharpZipLib/pull/648)]  `zip` fix ZipStrings typo__ by [_Friedrich von Never_](https://github.com/ForNeVeR)
*  __🚨 add tests for tar path traversal__ by [_nils måsén_](https://github.com/piksel)
*  __⚙️ add codeql analysis__ by [_nils måsén_](https://github.com/piksel)
*  __🚨 [[#636](https://github.com/icsharpcode/SharpZipLib/pull/636)] Fix unstable tests and switch to dotcover__ by [_nils måsén_](https://github.com/piksel)
*  __🚨 [[#634](https://github.com/icsharpcode/SharpZipLib/pull/634)] add an async version of the WriteZipOutputStream benchmark__ by [_Richard Webb_](https://github.com/Numpsy)
*  __⚙️ [[#628](https://github.com/icsharpcode/SharpZipLib/pull/628)] Limit code coverage to windows CI__ by [_nils måsén_](https://github.com/piksel)
*  __🚨 [[#627](https://github.com/icsharpcode/SharpZipLib/pull/627)] fix the expected/actual value ordering in unit tests__ by [_Richard Webb_](https://github.com/Numpsy)