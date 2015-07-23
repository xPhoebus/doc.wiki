* map的使用
1. 映射使用特定的流：ffmpeg -i in.mkv -map 0:0.0:0 -map 0:2.0:1 out.mp4
1. 使用全部流：ffmpeg -i in.mkv -map 0:v -map 0:a -map 0:s out.mkv