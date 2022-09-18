New minor release focusing on `async` and supporting newer frameworks.

Note that this version drops support for the EOL .NET 4.5 Framework, but adding explicit support for .NET 6.

## Features:

* ✨
  [[#672](https://github.com/icsharpcode/SharpZipLib/pull/672)]
  `gzip`
  __add GzipOutputStream async support__ 
  by [_nils måsén_](https://github.com/piksel)

* ✨
  [[#746](https://github.com/icsharpcode/SharpZipLib/pull/746)]
  `tar`
  __support for async streams__ 
  by [_Nathan_](https://github.com/nathan-c)

* ✨
  [[#689](https://github.com/icsharpcode/SharpZipLib/pull/689)]
  `zip`
  __make it possible to skip header tests__ 
  by [_nils måsén_](https://github.com/piksel)

* ✨
  [[#683](https://github.com/icsharpcode/SharpZipLib/pull/683)]
  `zip`
  __enable ZipOuputStream to write precompressed files__ 
  by [_Temtaime_](https://github.com/Temtaime)

* ✨
  [[#592](https://github.com/icsharpcode/SharpZipLib/pull/592)]
  `zip`
  __better string encoding handling__ 
  by [_nils måsén_](https://github.com/piksel)

* ✨
  [[#574](https://github.com/icsharpcode/SharpZipLib/pull/574)]
  `zip`
  __ZipOutputStream async support__ 
  by [_nils måsén_](https://github.com/piksel)



## Fixes:

* 🐛
  [[#642](https://github.com/icsharpcode/SharpZipLib/pull/642)]
  `zip`
  __handle iterating updated entries in ZipInputStream__ 
  by [_nils måsén_](https://github.com/piksel)

* 🐛
  [[#582](https://github.com/icsharpcode/SharpZipLib/pull/582)]
  `tar`
  __enable unix paths in tar RootPath__ 
  by [_sensslen_](https://github.com/sensslen)

* 🐛
  [[#766](https://github.com/icsharpcode/SharpZipLib/pull/766)]
  __replace uses of obsolete method `RNGCryptoServiceProvider`__ 
  by [_Yihezkel Schoenbrun_](https://github.com/yihezkel)

* 🐛
  [[#675](https://github.com/icsharpcode/SharpZipLib/pull/675)]
  `tar`
  __read full extended headers__ 
  by [_nils måsén_](https://github.com/piksel)

* 🐛
  [[#765](https://github.com/icsharpcode/SharpZipLib/pull/765)]
  `zip`
  __explicitly specify hash method for Rfc2898DeriveBytes__ 
  by [_Yihezkel Schoenbrun_](https://github.com/yihezkel)

* 🐛
  [[#754](https://github.com/icsharpcode/SharpZipLib/pull/754)]
  `zip`
  __skip reading position for non-seekable async streams__ 
  by [_nils måsén_](https://github.com/piksel)

* 🐛
  [[#750](https://github.com/icsharpcode/SharpZipLib/pull/750)]
  `zip`
  __0 in zip64 local sizes using descriptors__ 
  by [_nils måsén_](https://github.com/piksel)

* 🐛
  [[#736](https://github.com/icsharpcode/SharpZipLib/pull/736)]
  `zip`
  __dont fail test on 0 sizes and descriptor__ 
  by [_nils måsén_](https://github.com/piksel)

* 🐛
  [[#720](https://github.com/icsharpcode/SharpZipLib/pull/720)]
  `samples`
  __bump lib versions to v1.3.3__ 
  by [_nils måsén_](https://github.com/piksel)

* 🐛
  [[#669](https://github.com/icsharpcode/SharpZipLib/pull/669)]
  `zip`
  __use ushort for ITaggedData.TagID__ 
  by [_Richard Webb_](https://github.com/Numpsy)

* 🐛
  [[#666](https://github.com/icsharpcode/SharpZipLib/pull/666)]
  `tar`
  __permit slashed output dir__ 
  by [_nils måsén_](https://github.com/piksel)



## Other changes (not related to library code):

* ⚙️
  [[#727](https://github.com/icsharpcode/SharpZipLib/pull/727)]
  __use server 2019 for win builds__ 
  by [_nils måsén_](https://github.com/piksel)

* 🔧
  [[#670](https://github.com/icsharpcode/SharpZipLib/pull/670)]
  __remove the test bootstrapper__ 
  by [_Richard Webb_](https://github.com/Numpsy)

* 🚨
  [[#671](https://github.com/icsharpcode/SharpZipLib/pull/671)]
  __repeatability and refactoring__ 
  by [_nils måsén_](https://github.com/piksel)

* 📚
  [[#668](https://github.com/icsharpcode/SharpZipLib/pull/668)]
  `zip`
  __fix slash names in CleanName comment__ 
  by [_ueli-werner_](https://github.com/ueli-werner)

* 🔧
  [[#665](https://github.com/icsharpcode/SharpZipLib/pull/665)]
  __add release notes tooling__ 
  by [_nils måsén_](https://github.com/piksel)