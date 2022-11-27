# Examples

`./spectrogram audio.wav out.png`

![Spectrogram](https://raw.github.com/wiki/mireq/audio-spectrogram/simple.png)

`./spectrogram audio.wav out.png --scale --grid --colorbar`

![Spectrogram](https://raw.github.com/wiki/mireq/audio-spectrogram/scale.png)

`./spectrogram audio.wav out.png --linear --scale --colormap jet`

![Spectrogram](https://raw.github.com/wiki/mireq/audio-spectrogram/linear_jet.png)

`./spectrogram audio.wav out.png --grid --scale --colorbar --colormap nipy_spectral --gain_min -80 --gain_max -20 --step_size 256 --frequency_min 100 --frequency_max 10000`

![Spectrogram](https://raw.github.com/wiki/mireq/audio-spectrogram/custom_frequency.png)
