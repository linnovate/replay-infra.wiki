##How to stream Videos and TS files
___

so there are two main ways to stream videos/ts files:

1. [through tstools](#through-tstools) - available on ubuntu. (more recommended for TS files than the VLC)
2. [through the VLC player](#through-vlc-playerless-recommended-for-ts-files)

###Through tstools

first install [tstools](https://github.com/linnovate/replay-infra/wiki/tsTools), then run the commend:
`tsplay path/to/your/file.ts [IP]:[PORT]`

if you want to play it in loop, you can add `-loop` to the command, and then the tsplay will stream the file in loop until you stop it.
___

###Through VLC player(less recommended for TS files)

1. Install VLC player to your computer.
2. open VLC.
3. click on toolbar Media->Stream.
4. click on file tab->Add->(Add your file).
5. click Stream->Next.
6. on the list choose UDP(legacy) and click Add.
7. enter the Address (can be ip or dns).
8. choose port.
9. click Next.
10. choose your type of file and click next.
11. click stream.

now you stream file broadcast, you can control it like any movie with the stop and play buttons.

___

##manipulate files with ffmpeg

The ffmpeg command line can do lot of stuff, for our needs i will explain how:  
1. [record stream as is to the file system](#record-stream).  
2. [extract metadata from video](#Extract-metadata)(file system/stream broadcast).  
3. [convert ts video stream to mp4 format and opposite.](#converting-TS-video-stream)  
4. [limit time for the ffmpeg jobs.](#limit-time-for-almost-any-ffmpeg-command)  

Dont forget install [ffmpeg](https://trac.ffmpeg.org/wiki/CompilationGuide/Ubuntu)!

___

###Record stream

run the command `ffmpeg -i udp://[IP]:[PORT] -c copy /path/to/your/output/file`

**notice** that the address with the prefix *udp://*  
you can add the option `-y` and it will override if the file already exist.

> **more of ffmpeg:** you can see that there is `-i` option and `-c`, 
 
> `-i` is the input option, it define the input stream/file.  
> `-c` is the codec definition and you can see it set to copy.  



___

###Extract metadata

run the command `ffmpeg -i /path/to/your/file -c copy -map data-re -f data /path/to/your/output/file`  

you also can do that **on the fly** by change the path of the file to the address that streams it `udp://[IP]:[PORT]`

**notice** that if you dont map the video it wont work.

> **more of ffmpeg:** you can see the `-map` option and the `-f` option,  

> `-f` option is the format that you want the output will be, like mp4,data,subtitles and mpegts(TS).  

> `-map` is mapping option, every TS file made from many transport streams, that means that you can map every TS file to video, audio, subtitles or metadata.  
> it is dependent on the encoder that create the file, if he dont map it the ffmpeg wont know which stream belong to his type.  
> **but** that not prevent from you to map the file, you can map it with numbers:  
> you can map it like that: `-map 0:1/1:3/2:2`, the first number is for the number of input, if you have 2 inputs, so the first input will be 0 and the second will be 1.  
> the second number is the number of the stream (also start with **0**), so if you no the order of the streams you can extract the relevant stream by these method.



___

###converting TS video stream

To convert TS video stream to other format first you need to ensure that there is video stream in the file, else it will not work.  
to convert run the commend:  

**with** audio:  
`ffmpeg -i your/path/to/the/input/file -c:v copy -c:a copy -bsf:a aac_adtstoasc -copyts -movflags faststart -y your/path/to/the/output/file`

**without** audio:  
`
ffmpeg -i your/path/to/the/input/file -c:v copy -copyts -movflags faststart -y your/path/to/the/output/file`  

**important** you cant record and convert on the fly, if the process stop somehow the file wont be finalize and it will be useless.  

**these command are only for converting to mp4**

for converting to any other format run the command:  

`ffmpeg -i path/to/your/input/file` -c copy -f [format to convert] paht/to/your/output/file`  

___


###limit time for almost any ffmpeg command

all the command that i wrote **here** in this guide can be limit to certain time.  

just add to the command the `-t [time in seconds]` option after you define the input file/source with the `-i` option.

if you record on the fly it will record until the time you gave.
**note** if the source stop streaming before the time limit, the ffmpeg will wait until it will get to the time limit.

if you want to convert with limit, just add the `-t` to the converting command.
