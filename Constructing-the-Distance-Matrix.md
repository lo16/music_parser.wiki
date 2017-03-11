Using this fundamental package (which we will hopefully replace down the line with our own), we can convert .wav files into a Mel-Frequency Cepstrum Coefficient ([MFCC](https://en.wikipedia.org/wiki/Mel-frequency_cepstrum)).


A MFCC is a set of coefficients that make up the Mel-Frequency Cepstrum, or a representation of sound based on the Mel Scale. The Mel Scale is a a scale of pitches that are judged by the human ear to be equidistant from each other. Because the human ear does not perceive each unit of increase in pitch linearly, but rather logarithmically, this is a better representation of how humans perceive the progression of sound.

![A Logarithmic Mel Scale](https://upload.wikimedia.org/wikipedia/commons/thumb/a/aa/Mel-Hz_plot.svg/512px-Mel-Hz_plot.svg.png)
 
Once we can represent the MFCC in each time frame, we will be able to represent the "sound" in that period with a vector of coefficients. We can then calculate the distance between the coefficients of each time frame to calculate a distance matrix. We take the squared case so that we exponentially punish cases as they deviate from each other, as we want to reward and identify cases that are as similar as possible. As a simple case, we simply take the squared distance of MFCCs between two frames:

![Distance Squared of MFCC Vectors](http://i.imgur.com/KnCtubH.png)

Once we calculate the distance squared, we can use our code in dist_matrix.py to calculate a correlation matrix by frame:

![MFCC Similarity Matrix](http://i.imgur.com/C5Vb2ta.png)
