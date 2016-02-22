# Emscripten port

## Patch

Due to some issues with SDL2_mixer, you should apply this patch before building:

```diff
diff --git a/CMakeLists.txt b/CMakeLists.txt
index fb20bb5..cddfdcf 100644
--- a/CMakeLists.txt
+++ b/CMakeLists.txt
@@ -133,6 +133,10 @@ if (BUILD_STATIC_LIBS)
 	set(YAML_CPP_BUILD_TOOLS OFF CACHE BOOL "YAML: Build testing and parse tools" FORCE)
 	set(YAML_CPP_BUILD_CONTRIB OFF CACHE BOOL "YAML: Build contrib stuff in library" FORCE)
 	add_subdirectory(dependencies/yaml-cpp-noboost)
+
+	# SDL2_mixer
+	include_directories(dependencies/SDL2_mixer/build/include/SDL2)
+	add_subdirectory(dependencies/SDL2_mixer)
 else()
 	find_package(ENet REQUIRED)
 	find_package(yaml-cpp REQUIRED)
diff --git a/dependencies/SDL2_mixer/CMakeLists.txt b/dependencies/SDL2_mixer/CMakeLists.txt
new file mode 100644
index 0000000..23ce255
--- /dev/null
+++ b/dependencies/SDL2_mixer/CMakeLists.txt
@@ -0,0 +1,8 @@
+cmake_minimum_required(VERSION 2.8)
+project(SDL2_mixer)
+include(ExternalProject)
+ExternalProject_Add(libSDL2_mixer
+    HG_REPOSITORY http://hg.libsdl.org/SDL_mixer/
+    SOURCE_DIR ${CMAKE_CURRENT_SOURCE_DIR}
+    CONFIGURE_COMMAND ${CMAKE_CURRENT_SOURCE_DIR}/configure --prefix=${CMAKE_CURRENT_SOURCE_DIR}/build --disable-music-mod --disable-music-midi --disable-music-mp3
+    BUILD_COMMAND ${MAKE})
diff --git a/src/common/sfx.cpp b/src/common/sfx.cpp
index 4b9b31c..a5ba926 100644
--- a/src/common/sfx.cpp
+++ b/src/common/sfx.cpp
@@ -83,7 +83,8 @@ bool sfxSound::init(const string& filename)
 		reset();
 
 	cout << "load " << filename << "..." << endl;
-	sfx = Mix_LoadWAV(filename.c_str());
+	//sfx = Mix_LoadWAV(filename.c_str());
+	sfx = NULL;
 
     if (sfx == NULL) {
 		printf(" failed loading %s\n", filename.c_str());

```

# Build steps

```sh
unzip data.zip
mkdir build_js && cd build_js
emconfigure cmake .. -DNO_NETWORK=1 -DDISABLE_SYSLIB_CHECKS=1 -DUSE_SDL2_LIBS=1
emmake make libSDL2_mixer # run this too if you get SDL_mixer.h error
emmake make smw
```
