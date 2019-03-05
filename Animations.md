# Using ckb-next animations

## mviz (Music Visualizer)

### on Linux with PulseAudio:

After adding the mviz animation, you will need to use the PulseAudio Volume Control utility `pavucontrol` to set the capture device.

Once `pavucontrol` is open, switch to the `Recording` tab. There you will see the ckb-next music visualizer listed.
![pavucontrol](assets/animations/mviz/3f43ceb533f8.png)

Click on the dropdown located to the right, and select the device you want to use the visualizer on. Usually that will 
be one of the `monitor` ones, but you can also use it on microphones and line in.
![pavucontrol dropdown](assets/animations/mviz/57223d677d41.png)

### on macOS or Linux with PortAudio:
<u>macOS only:</u> You need to install software that creates an input device that lets you record system audio. Such software is [SoundFlower](https://github.com/mattingalls/Soundflower/releases).

By default, the music visualiser will capture audio from the default device, most likely the microphone.
Unfortunately, due to some limitations currently, the only way to choose a device is by incrementing the `Device ID` field in the visualiser settings. ![mviz settings dev id](assets/animations/mviz/mviz_settings.png)

`0` is the default device. Each positive non-zero number corresponds to one of the audio capture devices available on the system.