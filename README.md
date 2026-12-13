<table border="0">
  <tr>
    <td>
      <!-- VERSION -->v6.12.10<br>
      <!-- DATE -->13-Dec-2026<br>
      macOS<br>
      <a href="https://landenlabs.com">Home</a>
    </td>
    <td>
      <a href="https://landenlabs.com">
        <img src="screens/landen_labs_300.webp" width="300" alt="LanDen Labs">
      </a>
    </td>
  </tr>
</table>

# llcsv
### CSV command line tool

[![Build status](https://github.com/landenlabs/llcsv/actions/workflows/build.yml/badge.svg)](https://github.com/landenlabs/llcsv/actions/workflows/build.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
![Language](https://img.shields.io/badge/language-C%2B%2B17-blue.svg)
![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows-lightgrey.svg)

### Description

This program is still under development and not ready for users. 

 
### Builds
* OSX(M3)      Provided Xcode project
* Windows/DOS  Provided Visual Studio solution
 
### Visit home website
[https://landenlabs.com](https://landenlabs.com)
 
**Help screen**

<pre>
llcsv  Dennis Lang <!-- VERSION -->v6.12.10 (LandenLabs.com) <!-- DATE -->13-Dec-2026

Des: CSV manipulator command line tool
Use: llcsv [actions] ...
  General pipeline   input selection modify output
Actions:
   Inputs:
      inputFiles
      generate
   Selection:
      rows
      columns
      match
   Modify:
     appendRows
     appendColumns
     formatColumns (na)
     joinColumns (na)
     replaceColumns
     sort (na)
     transpose (na)
   Output:
     outputFiles
     outputTable
   Help:
     help action
Examples
</pre>

[Top](#top)

### Install on Windows (signed release)

Download `llcsv-<version>-x64.zip` from the [release](https://github.com/landenlabs/llcsv/releases),
unblock it, extract it, and run `powershell -ExecutionPolicy Bypass -File .\install-msix.ps1`.
`llcsv.exe` and its MSIX package are signed with a self-signed `CN=LanDen Labs` certificate, which
the script trusts with one UAC prompt. The package puts the `llcsv` command on your PATH.
`uninstall-msix.ps1` removes it again. See [how-to-install.md](how-to-install.md);
`scripts\build-dist.ps1` builds the signed zip locally.
