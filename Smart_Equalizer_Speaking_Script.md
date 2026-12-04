# Smart Equalizer: what to say on each slide

Short sentences in simple words. Read them out, or say them in your own way.

## Slide 1: Intro

Hello everyone.
We are Team T#2, Alhasan and Mohammed.
Our project is called the Smart Equalizer.
It makes recorded speech sound cleaner.
Think of a sound engineer at a wedding.
Before the speech, they listen to the microphone and fix it.
When the speaker stops talking, they turn the noise down.
Our program does the same thing by itself.
It only uses the maths we learned in this course.
No AI.

## Slide 2: Problem

So, what is the problem?
Most recordings have noise.
There are three common kinds.
First, rumble.
This is a low boom, like a fan or an electric hum.
Second, hiss.
This is a high 'shhh' sound, like an old radio.
Third, the pauses.
When you stop talking, there is no voice to cover the noise, so you hear the noise even more.
Our goal: pick the right fix by itself, and make the pauses quiet, without hurting the voice.

## Slide 3: Solution

Our solution has three simple steps.
Step one: listen.
We use the FFT to split the sound into seven parts, from low sounds to high sounds.
Like sorting coins by size.
Then we measure how loud each part is.
Step two: choose.
A simple rule looks at those numbers and says: this clip is clean, or it has rumble, or it has hiss.
Step three: clean.
We remove the noise, make the right parts louder or quieter, and quiet the pauses.
For the filter, we tried two types: FIR and IIR.
Both did the job well.
But the IIR needs about 30 times less work, and it is almost instant: less than 1 millisecond.
The FIR is late by 32 milliseconds.
So we picked the IIR.

## Slide 4: Architecture

This is the full path of the sound, like a factory line.
One: we open the file.
It can be almost any format, even a voice note or a video.
Two: the FFT measures the seven parts.
Three: the rule picks a preset: clean, rumble or hiss.
Four: spectral subtraction.
In the pauses, we learn what the noise sounds like, then we remove that noise from the whole recording.
Like taking a photo of an empty room, so you know what does not belong.
Five: the IIR equalizer turns each part up or down.
Six: the pause gate.
It turns the hiss down when nobody is talking.
Seven: we save the clean file.

## Slide 5: Data

Now the data.
We used three real speakers from LibriSpeech.
These are recordings of people reading audiobooks.
We added pauses and three kinds of noise: clean, rumble and hiss.
That gave us 45 clips.
To be fair, we used only speaker A to build the rule.
Speakers B and C were hidden, and we used them only for testing.
Like studying from one book, then taking an exam with new questions.
We also tested a real voice note from my phone.

## Slide 6: Results

Here are the results.
The chart shows the SNR.
That means how loud the voice is compared to the noise.
Higher is better.
Grey is before, green is after.
For rumble and hiss, we gained about 8 dB.
The clean clip barely changes, and that is correct, because it had little noise.
Below are three key numbers.
Our first rule was right only 60 percent of the time on new speakers.
We improved it, and it got 100 percent.
The pause gate removes 7 to 9 dB of hiss, and the voice almost does not change.
On the right is my phone recording.
Bright means loud.
Dark means quiet.
After cleaning, the pauses are dark.
They became 24 dB quieter.

## Slide 7: Future improvements

What can we do better?
One: my phone recording had a fan hum in the middle sounds.
None of our three presets was made for it.
So we can add a new preset for room hum.
Two: now we learn the noise once per file.
Next, it should keep learning when the noise changes.
Three: the IIR filter is very light and fast, so it could run live on a phone.
Four: test with more people, in real rooms, and ask real listeners what they think.

## Slide 8: Thank you

Thank you for listening.
You can try it yourself.
Open our Colab notebook, press run, and upload any recording, even a WhatsApp voice note or a video.
We are happy to answer your questions.

## Words to know if someone asks

- **FFT:** splits sound into low, middle and high parts.
- **dB (decibel):** how we measure loudness. 10 dB less sounds about half as loud.
- **SNR:** voice loudness compared to noise loudness. Higher is better.
- **Preset:** a ready-made setting, like a mode on a music player.
- **IIR / FIR:** two kinds of digital filter. IIR reuses its last outputs, so it needs much less work.
