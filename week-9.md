# Week 9

> Click picture to expand

#### Task 1:  

<ins>Verse</ins>

###### Spectogram  
<p align="center">
  <a href="https://yx-technology.github.io/MCA-2026/Verse.html">
    <img src="Verse (Spectogram).png" height="300">
  </a>
</p>

###### Mel Frequency Cepstral Coefficients (MFCC)
<p align="center">
  <a href="https://yx-technology.github.io/MCA-2026/Verse.html">
    <img src="Verse (MFCC).png" height="300">
  </a>
</p>

###### Chromogram
<p align="center">
  <a href="https://yx-technology.github.io/MCA-2026/Verse.html">
    <img src="Verse (Chromogram).png" height="300">
  </a>
</p>

###### Waveform
<p align="center">
  <a href="https://yx-technology.github.io/MCA-2026/Verse.html">
    <img src="Verse (Waveform).png" height="300">
  </a>
</p>

<ins>Bridge</ins>

###### Spectogram  
<p align="center">
  <a href="https://yx-technology.github.io/MCA-2026/Bridge.html">
    <img src="Bridge (Spectogram).png" height="300">
  </a>
</p>

###### Mel Frequency Cepstral Coefficients (MFCC)
<p align="center">
  <a href="https://yx-technology.github.io/MCA-2026/Bridge.html">
    <img src="Bridge (MFCC).png" height="300">
  </a>
</p>

###### Chromogram
<p align="center">
  <a href="https://yx-technology.github.io/MCA-2026/Bridge.html">
    <img src="Bridge (Chromogram).png" height="300">
  </a>
</p>

###### Waveform
<p align="center">
  <a href="https://yx-technology.github.io/MCA-2026/Bridge.html">
    <img src="Bridge (Waveform).png" height="300">
  </a>
</p>

<ins>Chorus</ins>

###### Spectogram  
<p align="center">
  <a href="https://yx-technology.github.io/MCA-2026/Chorus.html">
    <img src="Chorus (Spectogram).png" height="300">
  </a>
</p>

###### Mel Frequency Cepstral Coefficients (MFCC)
<p align="center">
  <a href="https://yx-technology.github.io/MCA-2026/Chorus.html">
    <img src="Chorus (MFCC).png" height="300">
  </a>
</p>

###### Chromogram
<p align="center">
  <a href="https://yx-technology.github.io/MCA-2026/Chorus.html">
    <img src="Chorus (Chromogram).png" height="300">
  </a>
</p>

###### Waveform
<p align="center">
  <a href="https://yx-technology.github.io/MCA-2026/Chorus.html">
    <img src="Chorus (Waveform).png" height="300">
  </a>
</p>

#### Task 2:  

<ins>Histogram</ins>

Verse

<table>
  <tr>
    <th>Spectogram</th>
    <th>MFCC</th>
    <th>Chromogram</th>
  </tr>
  <tr>
    <td><img src="Histogram - Verse (Spectogram).png" width="320" height="320"></td>
    <td><img src="Histogram - Verse (MFCC).png" width="320" height="320"></td>
    <td><img src="Histogram - Verse (Chromogram).png" width="320" height="320"></td>
  </tr>
</table>

Bridge

<table>
  <tr>
    <th>Spectogram</th>
    <th>MFCC</th>
    <th>Chromogram</th>
  </tr>
  <tr>
    <td><img src="Histogram - Bridge (Spectogram).png" width="320" height="320"></td>
    <td><img src="Histogram - Bridge (MFCC).png" width="320" height="320"></td>
    <td><img src="Histogram - Bridge (Chromogram).png" width="320" height="320"></td>
  </tr>
</table>

Chorus

<table>
  <tr>
    <th>Spectogram</th>
    <th>MFCC</th>
    <th>Chromogram</th>
  </tr>
  <tr>
    <td><img src="Histogram - Chorus (Spectogram).png" width="320" height="320"></td>
    <td><img src="Histogram - Chorus (MFCC).png" width="320" height="320"></td>
    <td><img src="Histogram - Chorus (Chromogram).png" width="320" height="320"></td>
  </tr>
</table>

<ins>MFCC Analysis</ins>  
MFCCs are used to tell instruments, artists or genres apart by determining which instrument is and voices are present and how they blend. So each track has a range of 20 MFCC values per moment, and the histogram charts it out as a visual representatio, giving us an insight to how often each value comes up in the track.

MFCC 0 shows the biggest differences. This first coefficient also picks up overall energy, so it shows how much the sound changes over a track:
- Bridge: a tall, narrow hump. The sound stays steady.
- Verse: about twice as wide, with extra values on the quieter side, which points to more variation and pauses between lines.
- Chorus: mostly a tight hump, plus a long thin tail of very quiet values. Almost all of that tail comes from the last few seconds, so it's the fade-out at the end.

The Chorus's fade-out also leaves small stray tails and bumps in MFCC 1–4.

MFCC 5–19 look almost the same in all three tracks. They're bell-shaped, centred near zero, and overlap by about 80–90%. So the histograms can't tell the tracks apart by sound character. The one small exception is MFCC 14–15 in the Chorus, which have two humps, suggesting it switches between two slightly different sound textures.

Overall, this is an expected result. MFCCs are good at telling different instruments, artists or genres apart, but these three tracks are all parts of the same song, with the same singer and the same band. So I expected their histograms to look very similar which they do. The differences that do show up mostly come from energy (steady Bridge, varied Verse, fading Chorus), which is better measured by the loudness feature. MFCC histograms are weaker at discriminating these tracks and would therefore benefit from using loudness when all the tracks are originate from the same song.

###### _Source: Nair, P. (2018, July 27). The dummy’s guide to MFCC. Prathena. https://medium.com/prathena/the-dummys-guide-to-mfcc-aceab2450fd_

<ins>Reflection</ins>  
When generating the histogram, I noticed that my Chromogram generated for all the 3 audio recordings are only limited to the first 12 histograms. Jupyter notebook also showed error when generating the histograms, stating that there isn't enough numbers to chart the graphs for the remaining 8 histograms. To prevent mixing up the numbers, I left it as it is. However, some research found that there is no error as the Chromagram is supposed to capture the individual notes being played. This is not tied to any octave, just a recording of the wetern notation on a scale (C, C#, D, D#, E, F, F#, G, G#, A, A#, B). With only 12 different note names, I believe thi would be a common appearance regardless of the songs. Going back to the Jupyter notebook, perhaps because it was coded to chart histograms from different sources. This jupyter notebook does not understand the context of the values it is analysing, which highlights the importance of my role in analysing the numbers and understanding what it represents. One such analysis of the Chromogram histograms is the frequency of notes, which then indicate the key of the piece. This should be consistent across the 3 audio files since they are the same song. Unique cases could also have songs changing keys, and without certain musical knowledge when doing this analysis, one might not be able to sysnthesise the information. 


[← Back to home](./)
