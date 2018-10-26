The project is supposed to be build for both Linux and Windows environments. 

The following is the folder structure that the project should follow:
```
.
├── lib/
│   ├── inc/
│   └── src/
├── test/
├── win_env/
├── linux_env/
└── tmp/
    ├── lib/
    │   ├── inc/
    │   └── obj/
    └── test/
        └── obj/
```

All the source code will be stored in the `./lib` folder. Headers and source code files will be stored in `./lib/inc` and `./lib/src` respectively.

Test code source files will be stored in `./test` folder.

Environment-specific files will be stored in `./win_env` (Visual Studio solution files) and `./linux_env` (makefiles) for Windows and Linux systems correspondingly.

Temporary folder (`./tmp`) will be used to store of executables and object files created during build process.