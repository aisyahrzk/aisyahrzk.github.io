---
layout: post
title: "more data didn't save me."
date: 2026-12-01 00:30 +0800
categories: research speech
---

I trained an Indonesian speech recognition model on 538 hours of audio, and it got worse. Then I trained it on 70 hours, and it got better.

Wait, what?

If you work in machine learning, you've probably heard this a hundred times: more data wins. I believed it too. I had a big pile of unlabelled Indonesian audio, so the plan felt obvious. Pseudo-label it, fine-tune the base model (Qwen3-ASR) on everything, watch the error rate go down. Simple, right?

It wasn't. The 538-hour model was worse than the base model on almost every test set. The 70-hour one was better. The only real difference was where the labels came from.

| fine-tune | WER vs base (spontaneous) | WER vs base (read) | noise clips turned into text |
|---|---|---|---|
| 70 h, labels from another model | 1.5% better | 2.6% worse | 3% |
| 538 h, labels from similar models | 3.8% worse | 19.7% worse | 94% |

*(Lower WER is better. The base model turns 100% of the noise clips into text.)*

So this post is about pseudo-labelling, and the few tricks that actually made a difference for me.

## 1. your ensemble needs to disagree

The 538-hour labels weren't a mystery. I made them myself with an autolabelling pipeline: run several ASR models on the same audio and keep the clips where they agree. It's the same idea as any ensemble. Different models learn different things, so when they all agree, the label is probably right.

The catch is in "different". My models weren't that different. They had similar architectures, so they made similar mistakes. When they agreed, it was often on the same wrong answer, and agreement can't catch a mistake everyone makes (lesson number one, I guess :P).

I only saw how bad it was when I compared the labels to what the base model outputs on the same audio. They matched on 74 to 81% of clips. The labels were mostly the model I was trying to improve.

That means I was teaching the model what it already says. Where it was right, nothing new. Where it was wrong, I was teaching it to be wrong more confidently. It's like studying for an exam using your own old answers.

This check takes ten minutes: run your base model on a sample, compute WER between its output and your labels. If most clips are near zero, your labelling pipeline is mostly your own model.

## 2. label with a different architecture

The 70-hour run used labels from WhisperX instead. Whisper is a different model, trained on different data, and it fails in different places. On spontaneous, messy Indonesian speech, it makes about a quarter fewer errors than Qwen. On read speech and in noise, Qwen is the stronger one.

So the goal isn't to turn Qwen into Whisper. It's to borrow the part Whisper knows that Qwen doesn't. A teacher that's strong exactly where your model is weak is worth much more than a teacher that's just "big".

## 3. use agreement as your confidence score

Once the models really are different, agreement starts to mean something. Where Whisper and Qwen agree, the label is probably right, because they rarely make the same mistake. Where they disagree, one of them is guessing.

Keeping only the clips where they agreed did better than picking the same number of hours at random. With similar models, agreement is cheap: they agree on the same mistakes, so the filter lets those through.

## 4. look at the label habits, not just the accuracy

The 538-hour set had no digits at all, so the model learned to write "6,5%" as *enam koma lima persen*, while the test sets write digits. Thousands of labels used the Malay spelling *kerana* instead of the Indonesian *karena*, and the model picked that up too.

None of this looks wrong when you skim a few rows. The sentences read fine. They're just shaped like the model that wrote them. Count digits, spelling variants and empty rows in your labels before training, because label habits become output habits.

## 5. check for benchmark leaks with n-grams

Pseudo-labelling usually means scraping a lot of audio, and some of it will be the same podcasts your test set came from. Exact matching won't catch it because the clips are cut differently. Checking for shared 8-grams between labels and test transcripts found a handful of leaked clips that exact match missed.

## 6. pseudo-labels can't say nothing

Every model I tried, Qwen and Whisper included, turns pure noise into text. So a pseudo-labelling pipeline will never give you an empty label. Your training data ends up with no examples of silence, and the model forgets that "nothing" is an answer.

The fix is to add them yourself: around 9% of rows that are just noise with an empty transcript. In a smaller run, that took noise hallucination from about one clip in seven down to about one in a hundred, at no cost anywhere else. If your model will ever hear hold music or a dead line, you want this.

## putting it together

With tricks 2 to 5, a 772-hour run cut errors on spontaneous speech by about 8% relative to the base model, with read speech about the same. It was the first fine-tune that clearly beat the base model there, and it had about 11% fewer errors than the 538-hour run. It doesn't have the noise rows from trick 6 yet, which is why it still hallucinates on 9% of noise clips. That's the next run.

| fine-tune | WER vs base (spontaneous) | WER vs base (read) | noise clips turned into text |
|---|---|---|---|
| 538 h, labels from similar models | 3.8% worse | 19.7% worse | 94% |
| **772 h, tricks 2–5** | **7.6% better** | 1.4% worse | 9% |

I should be honest about one thing: the 538-hour and 772-hour runs differ in more than just the labels (size, agreement threshold, digit handling, filtering). I can only explain the gap because I had tested each of those changes on its own in smaller runs before, and every one of them pointed the same way.

So was the lesson "more data is bad"? No. The 772-hour run is the best one I have. The lesson is that more data doesn't fix where the data came from.

Before you trust a label, ask who wrote it. If it's your own model, it's just talking back to you. If it's a different model that's strong where yours is weak, and they agree, that's where the learning is.
