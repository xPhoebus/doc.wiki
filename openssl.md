1. 需要安装:  perl, nasm
1. 需要使用 Visual Studio 的开发环境命令行运行下面的命令
1. perl Configure VC-WIN32 --prefix=E:\OpenSSL
1. ms\do_nasm.bat
1. nmake -f ms\nt.mak
1. nmake -f ms\nt.mak test  #测试
1. nmake -f ms\nt.mak install