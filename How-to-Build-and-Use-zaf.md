# How to Build and Use zaf

zaf is developed on Visual Studio directly. Thus to build zaf, just open the solution file `zaf.sln` and build the project `zaf` with proper configuration.

zaf is a static linked library, the building result is located in `out` directory, `out\Debug\zaf.lib` e.g..

To use zaf in your project, you need to add `src` directory to the header search path; and add the output directory, `out\Debug` e.g. to the library search path.