# Developing for GHOSTkit

If you would like to develop for GHOSTkit:

1. Get added to the project 
1. Build the full plugin dependency tree as if you were producing a plugin for release.  
1. Build the GHOSTkit independently of the dependency tree with debug symbols turned on.
1. Create branch for you development in the source directory
1. Edit files
1. Build/Test in the independent directory (not the master build directory)

## More Details
The GHOSTkit build system has multiple points of entry to facilitate easier development.  The Head of the build tree is the GHOST directory itself.  The CMakeLists.txt file in this directory will build all dependencies and the release version of the plugin.  The ghost-kit subdirectory also contains a CMakeLists.txt file that builds ONLY the plugin (not the dependencies) and requires a  pointer to the previously compiled dependencies.

### Subproject Examples
Here are a couple of examples for building components independent of the full build.  These builds REQUIRE that the full build has been performed, but once performed for the version of ParaView your are building against, it is not necessary to rebuild anything in the full dependency tree. If building on Geyser the full dependency tree  builds are already completed for ParaView 4.1 and ParaView 4.4.  The directories are:

```bash
# ParaView v. 4.1
\glade\scratch\jmurphy\ghost\builds\geyser\4.1

# ParaView v. 4.4
\glade\scratch\jmurphy\ghost\builds\geyser\4.4
```
These build directories can be used to facilitate rapid startup of development.

**(NOTE: Code is being updated to ensure conformity to these examples.  The examples may not work with all sub projects at this time.  I will remove this note once all projects are updated.)**

GHOSTkit Example 
``` bash
# First Compile the full dependency tree as per the instructions 
# on the Main page, then:
mkdir build-ghostkit
cd build-ghostkit
cmake ../GHOST/ghost-kit/ -DDEP_TREE={dep_tree_build_dir} -DDEBUG=true
gmake
```

LFM Example
``` bash
# First Compile the full dependency tree as per the instructions 
# on the Main page, then:
mkdir build-lfm
cd build-lfm
cmake ../GHOST/ghost-kit/lfm/ -DDEP_TREE={dep_tree_build_dir} -DDEBUG=true
gmake
```

## Current Sub-projects  
| Project | Directory | Notes  |
|:-------:|:---------:|:------:|
| GHOSTkit| GHOST/ghost-kit | Builds entire GhostKit Plugin |
| LFM   | GHOST/ghost-kit/lfm | Builds just the LFM reader |
| Enlil | GHOST/ghost-kit/enlil | Builds just the Enlil Reader |
| cxForm | GHOST/ghost-kit/cxForm | Builds the Transform Tools |
| CDAweb | GHOST/ghost-kit/CDAweb | Builds the NASA CDAweb interface tools |
| gkPlot | GHOST/ghost-kit/gkPlot  | Builds arbitrary grid helper source |
| SwFT | GHOST/ghost-kit/SwFT | Builds Experimental control interface (not built by default) |
