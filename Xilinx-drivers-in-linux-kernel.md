строчке из device-tree/vm2m-hls.dti  
`compatible = "xlnx,v-hls-sobel", "**xlnx,v-hls**`  
сответствует драйвер из ядра  
https://github.com/Xilinx/linux-xlnx/blob/master/drivers/media/platform/xilinx/xilinx-hls.c

строчке из device-tree/vm2m-hls.dti  
`compatible = "xlnx,axi-vdma-1.00.a"`  
сответствует драйвер из ядра  
https://github.com/Xilinx/linux-xlnx/blob/petalinux-v2013.04/drivers/dma/xilinx/xilinx_axivdma.c  
при этом если собирать ядро по инструкции  **embv\software\how-to-build-petalinux-image.txt**, то файл локально оказывается другой:  
`linux-xlnx/drivers/dma/xilinx/xilinx_vdma.c`  


./drivers/media/platform/xilinx/xilinx-vipp.c:668:	{ .compatible = "xlnx,video" },   

https://www.xilinx.com/support/documentation/ip_documentation/axi_videoip/v1_0/ug934_axi_videoIP.pdf  
http://www.wiki.xilinx.com/Xilinx+V4L2+driver    



**Это готоворит о том, что наш референс дизайн давно довольно старый, ядро, поддерживаемое Xilinx, на месте не стоит, а активно развивается**  