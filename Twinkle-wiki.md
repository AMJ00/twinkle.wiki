My [code](https://github.com/AMJ00/twinkle/blob/master/twinkle_twinkle.ino) for this week lights up 6 LEDs, in the same order and pacing as the first couple of lines of "Twinkle Twinkle Little Star".

It took me a minute to think of how to map out the code to get the LEDs to play the notes for the right amount of time and in the right sequence.  At first I thought I had to write a separate loop for each LED, that would last the entire duration of the song.  So I wrote out a table charting the entire delay time prior to the occurrence of each note, starting from 0.

[See PDF](https://github.com/AMJ00/twinkle/blob/master/twinkle%20twinkle%20charts.pdf) of charts and children's-songbook source material.

Eventually I realized that these loops would play in sequence, one after the other, instead of simultaneously.  So I just had to designate half and quarter notes, including pauses between, to keep the rhythm of the song.  

I think it would be interesting to use variable voltage to give a different feeling of attack and decay on the notes, so I used the variable output pins, thinking it would give me an opportunity to play with this in the future.

You can watch the video of the finished product [here](https://github.com/AMJ00/twinkle/blob/master/twinkle%20twinkle%20video.MOV):

