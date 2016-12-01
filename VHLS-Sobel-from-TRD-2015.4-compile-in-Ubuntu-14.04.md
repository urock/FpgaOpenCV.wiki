Лог сборки Vivado HLS проекта [http://www.wiki.xilinx.com/Zynq+Base+TRD+2015.4](http://www.wiki.xilinx.com/Zynq+Base+TRD+2015.4)


1. Первый запуск на компьютер Ubuntu 14.04 без доп библиотек

`$ cd embv_hls/embv/hardware/vivado_hls/sobel`
`$ vivado_hls run.tcl -tclargs zc702 200MHz`

`Generating csim.exe`
`/usr/bin/ld: warning: libjpeg.so.62, needed by /opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so, not found (try using -rpath or -rpath-link)`
`/usr/bin/ld: warning: libtiff.so.3, needed by /opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so, not found (try using -rpath or -rpath-link)`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `jpeg_resync_to_restart'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `TIFFReadRGBATile'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `TIFFSetWarningHandler'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `jpeg_std_error'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `jpeg_CreateDecompress'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `jpeg_start_compress'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `TIFFSetField'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `jpeg_set_quality'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `jpeg_read_header'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `TIFFClose'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `TIFFReadRGBAStrip'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `TIFFGetField'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `jpeg_alloc_huff_table'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `jpeg_destroy_decompress'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `jpeg_stdio_dest'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `TIFFReadEncodedTile'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `TIFFWriteScanline'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `jpeg_finish_compress'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `TIFFReadEncodedStrip'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `jpeg_destroy_compress'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `TIFFIsTiled'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `jpeg_finish_decompress'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `jpeg_set_defaults'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `TIFFOpen'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `TIFFSetErrorHandler'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `jpeg_start_decompress'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `jpeg_write_scanlines'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `TIFFRGBAImageOK'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `TIFFScanlineSize'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `jpeg_CreateCompress'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `jpeg_read_scanlines'`
`/opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so: undefined reference to `jpeg_stdio_src'`
`collect2: ld returned 1 exit status`


2. Установил libjpeg

`sudo apt-get install libjpeg62`

Стало лучше, jpeg ошибки пропали

3. В Ubuntu 14.04 нет встроенной libtiff версии 3, 
`   Generating csim.exe`
`/usr/bin/ld: warning: libtiff.so.3, needed by /opt/Xilinx/Vivado_HLS/2015.4/lnx64/tools/opencv/libopencv_highgui.so, not found (try using -rpath or -rpath-link)`


скачиваем и устанавливаем из исходников
wget http://download.osgeo.org/libtiff/tiff-3.9.6.zip
`unzip tiff-3.9.6.zip`
`cd tiff-3.9.6`
`./configure`
`make`
`sudo make install`

После этого осталась проблема
`   Generating csim.exe`
`./csim.exe: error while loading shared libraries: libtiff.so.3: cannot open shared object file: No such file or directory`

Даем команду 
`$ sudo ldconfig`

и Vivado HLS компиляция и симуляция проходят! 

   Generating csim.exe
`rows = 1080, cols = 1920, channels = 3, depth = 0`
`Test Passed!`


При этом OpenCV библиотеку никакую ставить не надо.  