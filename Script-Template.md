```yaml
Project:
  name: "ExampleScript"
  assets:
    video:
      meeting.mp4:
        subclip: [0,10]
    audio:
      music.mp3:
        timings: [0, 10]
    text: 
      "This is an expample!":
        timings: [0, 4]
        size: 50
        position: [center, center]
        margin: [0, 50, 50, 0]
        opacity: 0.6
      "also an example!":
        timings: [8,10]
    image:
      python_small.png:
        timings: [4, 8]
        position: [center, center]
      duck_small.png:
        timings: [5, 10]
        position: [left, top]
        margin: [0, 0, 100, 100]
  export:
    outputName: "output.mp4"
    isGIF: False
```