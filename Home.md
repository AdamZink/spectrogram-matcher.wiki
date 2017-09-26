### Welcome to the spectrogram-matcher wiki!

The goal of this project is to take an audio file as input, generate its spectrogram, then attempt to recreate the audio file, and finally minimize error by comparing original spectrogram to recreated spectrogram.

To start, the program will split frequencies into buckets, and the intensity of each bucket over time will drive sin wave amplitude in the recreated audio signal.

The audio signal is expected to overestimate the intensity of the original signal because the spectrogram has some artifacts around the edges of intense frequencies. Thus, the next step is to introduce a genetic algorithm with random mutation, and then optimize the difference between spectrograms to approaching 0.

Once the signal can be accurately recreated, the last step is to make computation more efficient. If there are any very low components in the signal, can they be filtered out without losing the character of the original audio?  Consider using a regression line for each frequency band so the audio can be represented with equations instead of many, many individual samples.