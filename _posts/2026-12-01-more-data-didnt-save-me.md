---
layout: post
title: "agreement means nothing if everyone thinks the same."
date: 2026-12-01 00:30 +0800
categories: research speech
---

I trained an Indonesian speech recognition model on 538 hours of audio, and it got worse. Then I trained it on 70 hours, and it got better.

Wait, what?

If you work in machine learning, you've probably heard this a hundred times: more data wins. I believed it too. I had a big pile of unlabelled Indonesian audio, so the plan felt obvious. Pseudo-label it, fine-tune the base model (Qwen3-ASR) on everything, watch the error rate go down. Simple, right?

It wasn't.

| fine-tune | WER vs base (spontaneous) | WER vs base (read) |
|---|---|---|
| 70 h, labels from a different model | 1.5% better | 2.6% worse |
| 538 h, labels from similar models | 3.8% worse | 19.7% worse |

*(Lower WER is better.)*

The 538-hour model was worse than the base model on almost every test set. The biggest difference between the two runs wasn't the amount of data. It was who wrote the labels.

So this post is about pseudo-labelling, and the few things that actually made a difference for me.

## 1. check who your labels sound like

I labelled the 538 hours with an autolabelling pipeline: run several ASR models on the same audio and keep the clips where they agree. It's the same idea as any ensemble. Different models learn different things, so when they all agree, the label is probably right.

The catch is in "different". My models weren't that different. They had similar architectures, so they made similar mistakes. When they agreed, it was often on the same wrong answer, and agreement can't catch a mistake everyone makes (lesson number one, I guess :P).

I only saw how bad it was when I compared the labels to what the base model outputs on the same audio. They matched on 74 to 81% of clips. The labels were mostly the model I was trying to improve.

So I was teaching the model what it already says. Where it was right, nothing new. Where it was wrong, I was teaching it to be wrong more confidently. It's like studying for an exam using your own old answers.

This check takes ten minutes: run your base model on a sample and compute WER between its output and your labels. If most clips are near zero, your labelling pipeline is mostly your own model.

## 2. pick a teacher that's strong where you're weak

The 70-hour run used labels from WhisperX instead. Whisper is a different architecture, trained on different data, and it fails in different places. On spontaneous, messy Indonesian speech, it makes about a quarter fewer errors than Qwen. On read speech and in noise, Qwen is the stronger one.

So the goal isn't to turn Qwen into Whisper. It's to borrow the part Whisper knows that Qwen doesn't. A teacher that's strong exactly where your model is weak is worth much more than a teacher that's just "big".

## 3. now agreement means something

Once the models really are different, agreement becomes useful. They rarely make the same mistake, so where they agree, the label is probably right. Where they disagree, one of them is guessing.

Keeping only the clips where the models agreed did better than picking the same number of hours at random. That's the same filter that failed me in step 1. The only change is that the voices in the room are now different.

## 4. look at the label habits, not just the accuracy

The 538-hour labels had no digits at all, so the model learned to write "6,5%" as *enam koma lima persen*, while the test sets write digits. Thousands of labels used the Malay spelling *kerana* instead of the Indonesian *karena*, and the model picked that up too.

None of this looks wrong when you skim a few rows. The sentences read fine. They're just shaped like the models that wrote them. Count digits and spelling variants in your labels before training, because label habits become output habits.

## 5. check for benchmark leaks with n-grams

Pseudo-labelling usually means scraping a lot of audio, and some of it will come from the same podcasts as your test set. Exact matching won't catch it, because the clips are cut differently. Checking for shared 8-grams between labels and test transcripts found a handful of leaked clips that exact match missed.

## putting it together

With steps 2 to 5, a 772-hour run cut errors on spontaneous speech by about 8% relative to the base model, with read speech about the same. It was the first fine-tune that clearly beat the base model there, and it had about 11% fewer errors than the 538-hour run.

| fine-tune | WER vs base (spontaneous) | WER vs base (read) |
|---|---|---|
| 538 h, labels from similar models | 3.8% worse | 19.7% worse |
| **772 h, steps 2–5** | **7.6% better** | 1.4% worse |

I should be honest about one thing: the 538-hour and 772-hour runs differ in more than just the labels (size, agreement threshold, digit handling, filtering). I can only explain the gap because I had tested each of those changes on its own in smaller runs before, and every one of them pointed the same way.

So was the lesson "more data is bad"? No. The 772-hour run is the best one I have. More data helps, but only when the labels carry something your model doesn't already know.

Before you trust a label, ask who wrote it. If it's models that think like yours, they're just agreeing with you. If it's a model that's strong where yours is weak, and they still agree, that's where the learning is.
