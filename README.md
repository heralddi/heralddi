I’m interested in how readers use what they’ve read so far to make sense of the next word.

## Research

**[Surprisal and the N400](https://github.com/heralddi/n400-surprisal-parts#results)**. I reanalysed published EEG data using GPT-2 small to separate information about which words came before a target from information about their order. The word-order component of surprisal was associated with N400 amplitude. It’s still unclear whether a bit of order information mattered more than a bit about which words came before.

**[Quantifiers in English and Mandarin](https://github.com/heralddi/enzh-quantifier-eval#results)**. I wrote 64 pairs of scenarios in English and Mandarin. On all 16 English scope items, Qwen2.5-0.5B picked the “different for everyone” continuation under summed log probability, and that continuation was shorter in tokens on 14 of those items.

**[Modelling *I hope what will happen*](https://github.com/heralddi/rsa-hope-wh)**. In my Rational Speech Act model, the listener has to work out both the speaker’s linguistic background and what they meant. I sketched a judgment study to test some of the model’s assumptions.

## Other work

- **[Minimal pairs](https://github.com/heralddi/minimal-pairs/blob/main/RESULTS.md)**. I used n-gram baselines on 5,000 BLiMP pairs to compare ranking two sentences with judging each one on its own.
- **[Dependency parsing](https://github.com/heralddi/morphosyntax-only-parsing)**. I built a parser in PyTorch to see how much syntactic structure gold morphosyntactic features recover in Czech and English.
- **[Technical writing](https://github.com/heralddi/rag-docs-assistant#the-sample-corpus)**. I write API documentation for work. I wrote a sample API manual and used it to compare three ways of finding the section that answers a question.
