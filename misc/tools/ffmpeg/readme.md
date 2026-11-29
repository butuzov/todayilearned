# `ffmpeg`

```shell
# Mass Convert mov to mp4 with downsample resize
for f in *.MOV; do ffmpeg -i $f -vf "scale=trunc(iw/1.5/2)*2:trunc(ih/1.5/2)*2" \
 	-c:v libx264 -crf 22 -preset medium \
	-c:a aac -b:a 92k \
	-map_metadata 0 -map 0:v:0 -map '0:a?' "resized/${f/MOV/mp4}"; 
done
```

- `-crf 22` - Constant Rate Factor (`0...51`, default commonly 23; 17–28 is often considered visually reasonable), and increasing CRF by +6 gives roughly half the bitrate/file size.
- `-map 0:v:0 -map '0:a?'`  mapping streams
