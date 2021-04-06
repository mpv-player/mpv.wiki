To select a different audio device for linux/alsa, edit ~/.config/mpv/mpv.conf and set by these examples:

# First output device on first card
audio-device=alsa/plughw:0,0

or

# First output device on second card
audio-device=alsa/plughw:1,0
