
### Annotations
Annotation - is a Mybuild syntax extantion allowing additional features for base element of language. There are several annotations for 'module' and 'source' keyword. Also there is @Runlevel annotation for system config (description) and @NoRuntime annotations for 'depends' keyword

#### Annotations for 'mods.conf'
##### @Runlevel
@Runlevel(num): It gives a recommendation to the build system for it to initialize the module in a certain order, at runtime. 

#### Annotations for 'module'

##### @App
@App: it makes a module look like a loadable application. It signals that such a module will need to initialize correctly all its sections(ie: .bss will be zeroed,etc).

##### @Cmd
@Cmd: Available module visible as command in Embox shell

##### @AutoCmd
@AutoCmd: Makes it possible to statically link non-library modules with their own main() to the embox build. It's used for cmd line utilities.

##### @Build

##### @BuildArtifactPath
BuildArtifactPath(): exports its content for other modules which must request this exports with @BuildDepends. 

For example, you want to use some QT includes in your cmd. Then QT exports its includes with @BuildArtifactPath:

```
@BuildArtifactPath(cppflags="-I$(abspath $(EXTERNAL_BUILD_DIR))/third_party/qt/core/install/include -I$(abspath $(EXTERNAL_BUILD_DIR))/third_party/qt/core/install/include/QtCore")
```

If you add @BuildDepends annotation to your cmd description you can use in your cmd something like `#Include <QtCursor.h>` . in other words it adds this variable (cppflags) to any compile lines that requires with @BuildDepends.

##### @BuildDepends
 It forces the particular module to be built after the modules specified inside @BuildDepends annotation. Also it adds to a compile line flags which is exported with `@BuildArtifactPath`

##### @DefaultImpl
##### @LinkerSection

#### Annotations for 'source'

##### @AddPrefix
@AddPrefix adds folder for source file(s)
##### @IncludeExport
##### @IncludePath
@IncludePath add folder for #include directives
##### @Cflags
@Cflags adds flags for C compiler
##### @InitFS
@InitFS exports specified file (source) into embox's initfs as part of rootfs.cpio archive.
optional parameter: target_dir="directory"

##### @Genereted

@Genereted(): Allows to execute any scripts to generate sources

For example:
```
	@Generated(script="$(MAKE) -f $(ROOT_DIR)/mk/script/qt-plugin.mk MK_PLUGIN_NAME=emboxfb")
	source "emboxfb.cpp"
```

There is no "emboxfb.cpp" at first. @Genereted() make execute script `"$(MAKE) -f $(ROOT_DIR)/mk/script/qt-plugin.mk MK_PLUGIN_NAME=emboxfb"` which generate it and then build system will use generated file

#### Annotations for 'depends'
##### @NoRuntime
@NoRuntime: prepends 'depends', the same as depends, without claiming an initialization order.

Some more information about Mybuild can be found in issue #1774.
