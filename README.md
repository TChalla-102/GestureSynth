# GestureSynth
A synth that uses hand tracking in real time to play most of the significant chords, with one hand choosing the root and modulating amplitude and the other choosing the chord quality.
# Gesture Synth

webcam controlled ambient synth thing using hand tracking

made with:

* opencv
* mediapipe
* numpy
* sounddevice

left hand:

* root note
* volume

right hand:

* chord quality

features:

* procedural pad synth
* realtime audio
* delay + reverb
* gesture smoothing
* circular ui controls

install:

```bash id="m17q1w"
pip install opencv-python mediapipe numpy sounddevice
```

run:

```bash id="j0mjw7"
python main.py
```

needs:

* webcam
* speakers/headphones
* python 3.10+

future stuff maybe:

* midi output
* more chords/scales
* recording
* better visuals
* fullscreen mode
