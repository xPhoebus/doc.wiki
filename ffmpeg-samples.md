* map的使用
1. 映射使用特定的流：ffmpeg -i in.mkv -map 0:0.0:0 -map 0:2.0:1 out.mp4
1. 使用全部流：ffmpeg -i in.mkv -map 0:v -map 0:a -map 0:s out.mkv
* 内嵌字幕
* ffmpeg -i input.mkv -filter_complex [0:v][0:s]overlay[v] -map [v] -map 0:a -acodec libvo_aacenc -ac 2 -ar 48000 -ab 320k output.mp4  