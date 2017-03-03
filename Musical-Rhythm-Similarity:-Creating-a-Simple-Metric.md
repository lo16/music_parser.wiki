The main goal of this project is to identify songs with similar intertemporal characteristics, and then group them together to assist a user in finding similar songs.

Since there is a wealth of literature around this subject, we will aim to start by replicating an intertemporal comparison algorithm that is low on computational requirements or complex modeling. We found Eric Battenberg's short 2007 paper, _Calculating Musical Rhythm Similarity_, to be a perfect fit for this criteria. In his work, he calculates a simplified tempo similarity matrix between two songs to determine how similar they are:
![Sample Tempo Similarity Matrix](http://i.imgur.com/85jsfoK.png)

For now, Our goal will be to replicate this paper and arrive at a similar matrix.