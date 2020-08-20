
### Annotations
Annotation - is a Mybuild syntax extantion allowing additional features for base element of language. There are several annotations for 'module' and 'source' keyword. Also there is @Runlevel annotation for system config (description) and @NoRuntime annotations for 'depends' keyword

#### Annotaions for 'module'

##### @App
##### @Cmd
##### @AutoCmd

##### @Build

##### @BuildArtifactPath
BuildArtifactPath() exports its content for other modules. 
For example, you want to use some QT includes in your cmd. Then QT exports its includes with @BuildArtifactPath:

@BuildArtifactPath(cppflags="-I$(abspath $(EXTERNAL_BUILD_DIR))/third_party/qt/core/install/include -I$(abspath $(EXTERNAL_BUILD_DIR))/third_party/qt/core/install/include/QtCore")

Then in your cmd you can use something like `#Include <QtCursor.h>`. And without @BuildArtifactPath these includes are not visible from your app.

add this variable to any compile line that requires the following module

##### @BuildDepends
 It forces the particular module to be built after the modules specified inside @BuildDepends annotation. Also it adds to a compile line flags which is exported with `@BuildArtifactPath`

##### @DefaultImpl
##### @LinkerSection

#### Annotaions for 'source'

##### @AddPrefix
##### @IncludeExport
##### @InitFS
##### @Genereted


Some more information about Mybuild can be found in issue #1774.
