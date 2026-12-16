---
title: 'AI detection is doomed to fail'
description: "A fact-checker on the radio explained how software recognizes AI music: the drummer is too perfect. My BS detector went off, so I fact-checked the fact-checker."
pubDate: 2026-12-16
writtenBy: assisted
---

Last weekend, I was listening to "[Het uur van de waarheid](https://www.vrt.be/vrtmax/luister/radio/h/het-uur-van-de-waarheid~11-174/het-uur-van-de-waarheid~11-39546-0/)", the fact-check program of VRT NWS on Radio 1. One of the fact-checkers explained why audio is so much harder to fact-check than images.

Now, at the risk of sounding like a post-truth conspiracy theorist (I'm NOT!), I have a problem with the term "fact-checking", at least in the way it's presented to us here in Flanders. 

For starters, the term seems very precise, but it's vague; it can mean anything from debunking lies to deciding whether something was "created by AI" or not (which, of course, is equally vague: there's a lot of grey between no-AI-involved and 100% generated). 

Second, fact-checking seems to imply it's a boolean decision: the thing is either fact or fiction, black or white. There's no room for grey, for nuance. And our world is full of it. 

Finally, the term makes it sound like the person doing the fact-checking is an expert on the topic. Often, they're not. Show me a picture of Bruges, and I'll believe someone who's been guiding tourists there for 20 years when they tell me it's not really Bruges. Much more than someone with a laptop who "looked it up on the internet". 

That means I'm always extra attentive when fact-checkers come explain their fact-checking. I find it irresistible to fact-check the fact-checked facts these fact-checkers spread. I'm also aware that this is probably very annoying to the people around me, but this is my blog, so I can write whatever the fact-check I want here :)  

Anyways, back to this particular one. The claim was that audio is much harder to fact-check than images. As an example, they mentioned Tidal: since December 9, Tidal [has banned](https://tidal.com/magazine/article/our-defense-of-human-creativity-begins/1-99824) music that's wholly AI-generated. And so the question was: how does Tidal know? 

The fact-checker's answer (my translation):

> [...] AI music is often a little too perfect. A human drummer will always sit a few nanoseconds or microseconds off the beat. Sometimes a bit on purpose, too, to put some feeling into the song. It's allowed to swing a bit, you know. But an AI drummer will always sit exactly on it. Now, I personally can't hear that. [...] But those detection tools can.

![Ace Ventura saying 'Reeeeally?'](../../assets/blog/ai-detection-is-doomed-to-fail/ace-ventura-really.png)

I mean, I know very few things about very few topics. And I'm not an *expert* musician, but I have been making music, both analog and digital, for most of my life. So when I heard this on the radio, my BS detector went off.  

So, let's fact-check the fact-checking of the fact-checker. (Yes, with my laptop, and the irony is not lost on me, but I'm giving you the links and sources, so feel free to fact-check me :))

1. Yes, human drummers are always a bit off the beat, and sometimes on purpose. And yes, programmed drums *can* be exactly on the beat.  
2. But no, programmed drums do not equal "AI music". We've been programming [synths](https://en.wikipedia.org/wiki/RCA_Mark_II_Sound_Synthesizer) since the Fifties, and [drums](https://en.wikipedia.org/wiki/Drum_machine) since the Seventies. 
3. In fact, drum machines have had a swing setting ever since Roger Linn's [LM-1](https://en.wikipedia.org/wiki/Linn_LM-1) (1979–80). It delays every other 16th note, which makes the beat *feel more human*.
4. There's quite a bit of research on how to humanize drum and other parts. For instance, in this 2011 [study](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0026457), researchers from the Max Planck Institute discovered that the rhythmic imperfections of human performance are not in fact statistically independent. In other words: there are *predictable patterns* in the human imperfections. Which is obviously great news if you're a music-generating AI trying to mimic humans. 

In short, a rhythm check doesn't find "AI made this". At best, it finds "a computer was involved", which has been routine practice for over 40 years. And if perfect timing is the tell, an AI could just add a little randomness, the same way studios already do. 

Now, to be fair, the fact-checker on the radio said a lot more than that, and some of it I agree with. For instance, he mentioned there's the possibility of forcing the AI to watermark its works. Those watermarks can then of course be used to detect AI-generated content "with 100% certainty". But it only works if the maker puts them there, obviously. 

## Doomed to fail

I think AI detection simply can't work. And that goes for more than drummers, text and images included: whatever a detector looks for, the next generator can work around it.

The detectors that actually exist, like [Deezer's](https://business.deezer.com/ai-detection/), or Ircam Amplify (the one Tidal [uses](https://www.musicbusinessworldwide.com/tidal-bans-fully-ai-generated-music-from-its-platform/)), look for traces the generator leaves in the sound (and not, as far as I could find, in the rhythm). Deezer's own paper [says](https://arxiv.org/html/2501.10111v1) its detectors break easily: after small changes to the audio, and on music generators they weren't trained on.

The only fingerprint that works is one the maker leaves on purpose. Since August 2, 2026, the [EU AI Act](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act) has required exactly that, and Anthropic now [watermarks](https://www.anthropic.com/news/claude-text-watermark) Claude's output. But that works because of a law, not because of detection. Or as the fact-checker put it himself: "If you have bad intentions, you don't do that."

And that's the answer I think he should have given about Tidal too, instead of a vague, and at least partly wrong, story about drummers: 
* Reliable AI detection is technically impossible, because if you can build a detector, you can build something that works around it. 
* It only works if the maker cooperates and willingly inserts fingerprints. However, unless a law forces them, makers have no reason to. Quite the opposite: detected tracks get removed (on Tidal) or [tagged](https://newsroom-deezer.com/2025/06/deezer-launches-worlds-first-ai-tagging-system-for-music-streaming/) (on Deezer).
