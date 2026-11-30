---
layout: post
title: "more data didn't save me."
date: 2026-12-01 00:30 +0800
categories: research speech
---

I trained an Indonesian speech recognition model on 538 hours of audio, and it got worse. Then I trained it on 70 hours, and it got better.

Wait, what?

If you work in machine learning, you've probably heard this a hundred times: more data wins. I believed it too. So when I had a big pile of labelled Indonesian audio, the plan felt obvious. Take the base model (Qwen3-ASR), fine-tune it on everything, watch the error rate go down. Simple, right?

It wasn't.

The 538-hour model was worse than the base model on almost every test set, by about 4% relative on spontaneous speech and almost 20% on read speech. And there was one thing that really bothered me: when I fed it clips of pure noise, no speech at all, it confidently transcribed almost every single one. The 70-hour model only did that a few times out of a hundred.

| fine-tune | WER vs base (spontaneous) | WER vs base (read) | noise clips turned into text |
|---|---|---|---|
| 70 h, labels from another model | 1.5% better | 2.6% worse | 3% |
| 538 h, "gold" labels | 3.8% worse | 19.7% worse | 94% |

*(The base model turns 100% of the noise clips into text. Lower WER is better.)*

So I went back and looked at the labels. They were called "gold", so I never really questioned them (lesson number one, I guess :P). When I compared them to what the base model outputs on the same audio, they matched on 74 to 81% of clips.

The gold labels were mostly the model itself.

That means I was teaching the model what it already says. Where it was right, nothing new. Where it was wrong, I was teaching it to be wrong more confidently. It's like asking someone to study for an exam using their own old answers.

Once I knew where to look, the damage was everywhere. The labels had no digits at all, so the model learned to write "6,5%" as *enam koma lima persen*, while the test sets write digits. Thousands of labels used the Malay spelling *kerana* instead of the Indonesian *karena*, and the model picked that up too. And there were no examples of silence, so it forgot how to say nothing. None of this looks wrong when you skim a few rows. The sentences read fine. They're just shaped like the model that wrote them.

## borrowing someone else's strengths

The 70-hour run used labels from a different model, WhisperX. That choice turned out to be the whole point.

Whisper and Qwen are good at different things. On spontaneous, messy Indonesian speech, Whisper makes about a quarter fewer errors than Qwen. On read speech and in noise, Qwen is the stronger one. So I didn't want to turn Qwen into Whisper. I wanted to borrow the part Whisper knows that Qwen doesn't.

And because the two models make *different* mistakes, comparing them tells you something. Where they agree, the label is probably right. Where they disagree, one of them is guessing. Keeping only the clips where they agreed did better than picking the same number of hours at random. With your own model's labels you get none of that: it always agrees with itself.

## the fix was boring

Same training recipe, better data:

- labels from the other model, kept only where the models agree
- digits kept as digits
- benchmark clips filtered out by 8-gram overlap (a handful had sneaked into the scraped audio)

There's one more trick I found in a smaller run: add around 9% of rows that are just noise, with an empty transcript. That alone took noise hallucination from about one clip in seven down to about one in a hundred, at no cost anywhere else. The 772-hour run below doesn't have those rows yet, which is why it still hallucinates on 9% of noise clips.

The new run, 772 hours, cut errors on spontaneous speech by about 8% relative to the base model, while read speech stayed about the same. It was the first fine-tune that clearly beat the base model there, and it had about 11% fewer errors than the 538-hour run.

| fine-tune | WER vs base (spontaneous) | WER vs base (read) | noise clips turned into text |
|---|---|---|---|
| 538 h, "gold" labels | 3.8% worse | 19.7% worse | 94% |
| **772 h, other model's labels + cleanup** | **7.6% better** | 1.4% worse | 9% |

So was the lesson "more data is bad"? No. The 772-hour run is the best one I have. The lesson is that more data doesn't fix where the data came from. Eight times the hours couldn't make up for labels that were mostly the model's own output.

I should be honest about one thing: the 538-hour and 772-hour runs differ in more than just the labels (size, agreement threshold, digit handling, filtering). I can only explain the gap because I had tested each of those changes on its own in smaller runs before, and every one of them pointed the same way.

If I could tell myself one thing before starting, it would be this: before you trust a label, ask who wrote it. If it's your own model, it's just talking back to you. If it's a different model that's strong where yours is weak, and they agree, that's where the learning is.
