The main goal of this project is to identify songs with similar intertemporal characteristics, and then group them together to assist a user in finding similar songs.

Since there is a wealth of literature around this subject, we will aim to start by replicating an intertemporal comparison algorithm that is low on computational requirements or complex modeling. We found Eric Battenberg's short 2007 paper, _Calculating Musical Rhythm Similarity_, to be a perfect fit for this criteria. In his work, he calculates a simplified tempo similarity matrix between two songs to determine how similar they are:
![Sample Tempo Similarity Matrix](http://i.imgur.com/85jsfoK.png)

For now, Our goal will be to replicate this paper and arrive at a similar matrix.

But first, let's take a look at how another GitHub [audio library by tyiannak](https://github.com/tyiannak/pyAudioAnalysis/wiki/3.-Feature-Extraction) does feature extraction for music. We will have an accompanying script in example.py to reflect the results of this small exercise.

Using pyAudioAnalysis, we will parse a single channel wav file of Gen Hoshino's "Koi". We extract and plot the [Zero-crossing Rate](https://en.wikipedia.org/wiki/Zero-crossing_rate)(ZCR) and [energy]https://en.wikipedia.org/wiki/Energy_(signal_processing). The ZCR represents the rate a signal changes between positive and negative, or how fast the signal is fluctuating. The largest spikes would occur when there is a wide range of signal magnitudes in the sampling frame. The energy represents the sum squared of magnitude of the signal. This measure is more noisy. However, it will give us an idea of the average size of the magnitudes at each frame.
![Sample Tempo Similarity Matrix](http://i.imgur.com/5ehMGtk.png)

Plotting the Spectrogram, we can see that the numbers aren't making too much sense. We will have to come back to see what's wrong here down the line.
![Spectrogram](http://i.imgur.com/6C1GKmk.png)

Looking at the Chromagram, or spread of different notes played over time, we can see how towards the end, there is a concentration of notes in G and D. Once again, we see the clear jump and transition int eh two segments of the song.
![Chromagram](http://i.imgur.com/Vw5Y5dq.png)

We can then calculate the beats per minute (BPM), which represents how many beats of the song occur in a minute. We can see that most frames have around 150 bpm, with some running higher, some running lower.
![BPM Frequency](http://i.imgur.com/qhvEiiZ.png)

With our core tools in place though, let's begin constructing a simple intertemporal feature extraction module from scratch.

(work in progress)
