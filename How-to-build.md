# Gradle project builds

Gradle in combination with bndtools make the build process straight forward. First execute 
```
./gradlew tasks
```
from the repository folder.
The `Export tasks` section of the results lists multiple export tasks correlating to the bndrun files provided inside the projects.

The result of the export task in gradle is an executable jar file which is located in `<repository_topLevel>/<project_folder>/generated/distributions/executable`

Note: `<yourPlatform>` equals to either `linux.gtk`,`win32.win32` or `macosx.cocoa`.

### example.rcp.headless - EquinoxApp

To export the headless EquinoxApp project execute

```
./gradlew export.12_equinoxapp_<yourPlatform>.x86-64
```

### example.rcp.ui - RCP UI

To export the RCP UI project execute

```
./gradlew export.ui_<yourPlatform>.x86-64
```

### example.rcp.app.ui - APP UI

To export the APP UI project execute

```
./gradlew export.app.ui_<yourPlatform>.x86-64
```