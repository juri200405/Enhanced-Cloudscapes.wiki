Initial setup from clone project to build .xpl file.

# X-plane SDK
1. Download SDK from https://developer.x-plane.com/sdk/plugin-sdk-downloads/ and extract.
1. Set Path to `CHeaders/XPLM` & `Libraries/Win/XPLM_64.lib` into `XPLM_SDK_INCLUDE_DIRECTORY` & `XPLM_SDK_LIBRARY_FILE` in CMake Setting, respectively.

SDK reference : http://www.xsquawkbox.net/xpsdk/mediawiki/Main_Page

# glm
1. Download zip from https://github.com/g-truc/glm/releases and extract.
1. Set Path `glm-x.x.x.x/glm` into `GLM_INCLUDE_DIRECTORY` in CMake Setting.

glm repository : https://github.com/g-truc/glm

# glew
glew page : http://glew.sourceforge.net/
download, extract and set Path to `include` into `GLEW_INCLUDE_DIRECTORY`

# libpng
libping page : http://www.libpng.org/pub/png/libpng.html

# zlib
zlib page : https://zlib.net/