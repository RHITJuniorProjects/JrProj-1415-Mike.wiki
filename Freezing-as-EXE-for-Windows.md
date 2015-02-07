Installing the proper dependencies Python and Firebase inside of GitBash and/or Cygwin is a serious hassle. To simplify this, we "freeze" both the initializer and the git hook as Windows executables and a bunch of DLLs.

To do this, we use the cx_Freeze python module and a few custom setup scripts. The setup scripts are aptly named setup.py and are located in both the ~/Initializer/WindowsEXE and ~/Git/Hooks/WindowsEXE directories.

Run the setup scripts as `python setup.py build`. The compiled output is placed into ./build/exe.win32-2.7. If the change is minor, it is likely that the only file that is modified is library.zip.

There is one necessary file that is not produced by the setup script, `cacert.pem`. This file is used by the requests library which the firebase api makes heavy use of. For whatever reason, the library designers decided to keep the authentication code in a config file. cx_Freeze cannot freeze outside config files into the code, so this file must be manually copied into place.

If in the future the need arises to freeze more files, use the following format to create setup.py

```
import sys
import requests
from cx_Freeze import setup, Executable

include_files = [<outside dependencies here>]

build_exe_options = {"include_files":[<include libraries that reference outside files here>]],
                      <any other fancy options that you may need>
                    }
setup( name = "<program>"
       version = "<doesn't matter at all>"
       description = "<description>"
       options = { "build_exe": build_exe_options },
       executables = [Executable("<file to compile>")])

```