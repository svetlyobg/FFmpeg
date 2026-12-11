# FFmpeg
FFmpeg | yt-dlp | Exiftool

![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/FFmpeg)
![GitHub last commit](https://img.shields.io/github/last-commit/svetlyobg/FFmpeg)
![GitHub commit activity](https://img.shields.io/github/commit-activity/y/svetlyobg/FFmpeg)
![GitHub stars](https://img.shields.io/github/stars/svetlyobg/FFmpeg)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/FFmpeg)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/FFmpeg)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)

[![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?logo=ffmpeg&logoColor=white)](https://www.ffmpeg.org/download.html#build-windows)
[![yt-dlp](https://img.shields.io/github/v/release/yt-dlp/yt-dlp?label=yt-dlp&color=red)](https://github.com/yt-dlp/yt-dlp/releases)
[![ExifTool](https://img.shields.io/badge/ExifTool-blue)](https://exiftool.org/)

[Изтегли](https://www.ffmpeg.org/download.html#build-windows)

## Конвертиране на видео от mkv към mp4

```ffmpeg -i 1.mkv -c:v libx263 -c:a aac 1.mp4```

## Конвертиране на видео от mp4 към mkv

`ffmpeg -i bg.mp4 -c copy -map_metadata 0 bg.mkv`

## Експортиране на част от видеофайл между 54-та и 59-та минута

ffmpeg -i bg.mp4 -ss 00:54:00 -to 00:59:00 -c copy bg_54_59.mp4

## Вграждане на български субтитри

ffmpeg -i bg.mkv -i bg.srt -map 0 -map 1:s:0 -c copy -metadata:s:s:1 language=bul -metadata:s:s:1 title="Bulgarian Subtitles (SRT)" bg_subs.mkv

## Разделяне на видео на 15 минутни сегменти

ffmpeg -i bg.mkv -c copy -map 0 -segment_time 00:15:00 -f segment -reset_timestamps 1 bg%03d.mkv

## Извличане на аудио без повторно кодиране (по-бързо)

ffmpeg -i video.mp4 -vn -acodec copy audio.aac

## Извличане с конвертиране в MP3

ffmpeg -i video.mp4 -q:a 0 -map a audio.mp3

## Конвертиране към AAC/M4A формат за iOS

ffmpeg -i "ВИДЕО.mp4" -vn -c:a aac -b:a 192k -map_chapters 0 -map_metadata 0 "ВИДЕО.m4a"

## Извличане на част от аудиото (по време)

ffmpeg -i video.mp4 -ss 00:01:00 -t 00:00:30 -q:a 0 -map a clip.mp3

## Използване на видеокарта Nvidia

ffmpeg -i input.mp4 -c:v h264_nvenc -preset p5 -b:v 5M -c:a copy output_h264_nvenc.mp4

ffmpeg -i input.mp4 -c:v hevc_nvenc -preset p5 -b:v 3M -c:a copy output_hevc_nvenc.mp4

ffmpeg -hwaccel cuvid -c:v h264_cuvid -i input.mp4 -c:v h264_nvenc -preset p5 -b:v 5M -c:a copy output_gpu_decode_encode.mp4

## Извличане на всички кадри

ffmpeg.exe -i .\bg.mkv bg%03d.jpg

## Оптимизиране за уеб

ffmpeg -i input.mkv -c:v libvpx-vp9 -crf 40 -b:v 0 -an webm.webm
ffmpeg -i input.mkv -c:v libx264 -crf 24 -movflags faststart -an h264.mp4
ffmpeg -i input.mkv -c:v libx265 -crf 28 -tag:v hvc1 -movflags faststart -an h265.mp4

## Комбиниране на аудио и картина във видео

ffmpeg -loop 1 -i image.png -i audio.wav -c:v libx265 -crf 28 -tag:v hvc1 -pix_fmt yuv420p -c:a aac -b:a 192k -shortest output.mp4

## Теглене със субтитри и бисквитки

`ffmpeg -i 1.mkv -c:v libx264 -c:a aac 1.mp4`
yt-dlp --js-runtimes node --cookies .\youtube.com_cookies.txt --write-subs --write-auto-subs --sub-lang en --convert-subs srt "URL"
```

***

# yt-dlp
yt-dlp

[Изтегли](https://github.com/yt-dlp/yt-dlp/releases)

## Изтегляне на видео

yt-dlp "URL"

## За съвместимост с iPhone и QuickTime - H.264 видео и AAC аудио в MP4 контейнер

yt-dlp -f "bv*[vcodec^=avc1]+ba[acodec^=mp4a]/bv*[vcodec^=avc1]+ba/b[ext=mp4]" --merge-output-format mp4 -o "%(title)s [%(id)s].%(ext)s" <URL>

## Използване на видеокарта Nvidia

yt-dlp -f bestvideo[ext=mp4]+bestaudio[ext=m4a] <URL>

ffmpeg -i "изтеглено_видео.mp4" -i "изтеглено_аудио.m4a" -c:v h264_nvenc -preset p5 -b:v 5M -c:a aac -b:a 192k final_video.mp4

```
--postprocessor-args "-c:v h264_nvenc -preset p5 -b:v 5M -c:a copy": Тези аргументи се предават на FFmpeg. Тук казваме на FFmpeg да прекодира видеото с h264_nvenc и да копира аудиото.
```

## Изтегляне на YouTube playlist

yt-dlp -f "bestvideo+bestaudio/best" --merge-output-format mp4 --output "%(playlist_index)s - %(title)s.%(ext)s" <URL_на_плейлиста>

## Изтегляне на YouTube MP4 видео с вграждане на метаданни

yt-dlp -f "bestvideo+bestaudio/best" --embed-thumbnail --embed-metadata --add-metadata --parse-metadata "%(uploader)s:%(artist)s" --postprocessor-args "-metadata comment='Downloaded with yt-dlp'" --output "%(uploader)s - %(title)s (%(id)s).%(ext)s" --recode-video mp4 <видео_линк>

## Най-добро комбинирано изтегляне на видео и аудио

yt-dlp -f "bv*+ba/best" <video_url>

## Изтегляне на видео със специфично име

yt-dlp -o "NAME.%(ext)s" "URL"

## Най-добър MP4 формат (широко съвместим)

yt-dlp -f "bv*[ext=mp4]+ba[ext=m4a]/b[ext=mp4]" <видео_линк>

## Команда за изтегляне само на най-доброто видео

yt-dlp -f "bv*" <видео_линк>

## Само аудио (например за музика)

yt-dlp -f "bestaudio" --extract-audio --audio-format mp3 <видео_линк>

## Изтегляне само на MP4 видео (ако трябва конкретен формат)

yt-dlp -f "bv*[ext=mp4]" <видео_линк>

## Списък с всички налични формати

yt-dlp --list-formats <видео_линк>

## Изтегляне на специфична част от видео

yt-dlp -f "(bestvideo+bestaudio/best)[protocol!*=dash]" --external-downloader ffmpeg --external-downloader-args "ffmpeg_i:-ss 00:43:16.00 -to 01:05:00.00" <видео_линк>

# Exiftool

exiftool -all= file.extension