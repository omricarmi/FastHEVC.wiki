**convert raw .avi video (itu601 files) to .yuv using ffmpeg**

 ffmpeg -i '/home/omriharel/Desktop/itu601/football1.avi' -c:v rawvideo -pix_fmt yuv420p '/home/omriharel/Desktop/itu601/yuv/football1.yuv'
