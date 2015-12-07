# 一个workspace中的动态库打包发布
1. 在app的项目中的 Build Phase 中添加一个 Run Script
1. 在 shell 中输入脚本<br>
`cp $BUILT_PRODUCTS_DIR/libXXXXX.dylib $BUILT_PRODUCTS_DIR/$EXECUTABLE_FOLDER_PATH/`<br>
`install_name_tool -change /usr/local/lib/libXXXXX.dylib @executable_path/libXXXXX.dylib $BUILT_PRODUCTS_DIR/$EXECUTABLE_PATH
`
1. 查看应用依赖的动态库<br>otool  -L  应用程序<br>
[[xcode的环境变量]]