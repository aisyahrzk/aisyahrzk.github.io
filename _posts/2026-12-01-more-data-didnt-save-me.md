---
layout: post
title: "more data didn't save me."
date: 2026-12-01 10:00 +0800
categories: research speech
published: false
---

I trained an Indonesian speech recognition model on 538 hours of audio, and it got worse. Then I trained it on 70 hours, and it got better.

Wait, what?

If you work in machine learning, you've probably heard this a hundred times: more data wins. I believed it too. So when I had a big pile of labelled Indonesian audio, the plan felt obvious. Take the base model (Qwen3-ASR), fine-tune it on everything, watch the error rate go down. Simple, right?

It wasn't.

The 538-hour model lost to the base model on almost every test set. And there was one number that really bothered me: when I fed it 100 clips of pure noise, no speech at all, it confidently transcribed 94 of them. The 70-hour model only did that 3 times.

| model | WER (spontaneous) | WER (read) | noise clips → text |
|---|---|---|---|
| base | 0.1249 | 0.0955 | 100/100 |
| 70 h, WhisperX labels | 0.1230 | 0.0980 | 3/100 |
| 538 h, "gold" labels | 0.1297 | 0.1143 | 94/100 |

So I went back and looked at the labels. They were called "gold", so I never really questioned them (lesson number one, I guess :P). When I compared them to what the base model outputs on the same audio, they matched on 74 to 81% of clips.

The gold labels were mostly the model itself.

That means I was teaching the model what it already says. Where it was right, nothing new. Where it was wrong, I was teaching it to be wrong more confidently. It's like asking someone to study for an exam using their own old answers.

Once I knew where to look, the damage was everywhere. The labels had no digits at all, so the model learned to write "6,5%" as *enam koma lima persen*, while the test sets write digits. Around 4,000 labels used the Malay spelling *kerana* instead of the Indonesian *karena*, and the model picked that up too. And there were no examples of silence, so it forgot how to say nothing. None of this looks wrong when you skim a few rows. The sentences read fine. They're just shaped like the model that wrote them.

The fix was honestly boring. Same recipe, different labels: transcripts from a different model (WhisperX), digits kept as digits, benchmark clips filtered out by 8-gram overlap (19 of them had sneaked into the scraped audio), and around 9% of rows that are just noise with an empty transcript. That last one alone took noise hallucination from 14 out of 100 down to 1, at no cost anywhere else.

The new run, 772 hours, got 0.1154 on spontaneous speech. It was the first fine-tune that clearly beat the base model there.

So was the lesson "more data is bad"? No. The 772-hour run is the best one I have. The lesson is that more data doesn't fix where the data came from. Eight times the hours couldn't make up for labels that were mostly the model's own output.

If I could tell myself one thing before starting, it would be this: before you trust a label, ask who wrote it. Sometimes the answer is your own model, talking back to you.
