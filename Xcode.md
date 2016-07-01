# 一个workspace中的动态库打包发布
1. 在app的项目中的 Build Phase 中添加一个 Run Script
1. 在 shell 中输入脚本<br>
`cp $BUILT_PRODUCTS_DIR/libXXXXX.dylib $BUILT_PRODUCTS_DIR/$EXECUTABLE_FOLDER_PATH/`<br>
`install_name_tool -change /usr/local/lib/libXXXXX.dylib @executable_path/libXXXXX.dylib $BUILT_PRODUCTS_DIR/$EXECUTABLE_PATH
`
1. 一个脚本
`
function instaoo_dylib()
{
	install_name_tool -change $1 ./$1 navigator 
}

instaoo_dylib libopencv_calib3d.2.4.dylib
instaoo_dylib libopencv_contrib.2.4.dylib
instaoo_dylib libopencv_core.2.4.dylib
instaoo_dylib libopencv_features2d.2.4.dylib
instaoo_dylib libopencv_flann.2.4.dylib
instaoo_dylib libopencv_gpu.2.4.dylib
instaoo_dylib libopencv_highgui.2.4.dylib
instaoo_dylib libopencv_imgproc.2.4.dylib
instaoo_dylib libopencv_legacy.2.4.dylib
instaoo_dylib libopencv_ml.2.4.dylib
instaoo_dylib libopencv_nonfree.2.4.dylib
instaoo_dylib libopencv_objdetect.2.4.dylib
instaoo_dylib libopencv_ocl.2.4.dylib
instaoo_dylib libopencv_photo.2.4.dylib
instaoo_dylib libopencv_stitching.2.4.dylib
instaoo_dylib libopencv_superres.2.4.dylib
instaoo_dylib libopencv_video.2.4.dylib
instaoo_dylib libopencv_videostab.2.4.dylib
`<br>
1. 查看应用依赖的动态库<br>otool  -L  应用程序<br>
1. [[xcode的环境变量]]