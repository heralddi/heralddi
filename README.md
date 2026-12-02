## Herald Di

I’m a computational psycholinguist interested in how readers use context to predict words and interpret sentences. I study these questions with language models, EEG recorded during reading, and materials I write in English and Mandarin.

### Selected research

**Which parts of word surprisal predict the N400?** I reanalysed 32,033 trials from a published EEG dataset. My Python implementation reproduced 160 of 162 published model fits within tolerance. I then used GPT-2 small to separate information about which words preceded a target from information about their order. Word-order information predicted N400 amplitude. Whether it mattered more per bit than word identity remained open. [Analysis and figures](https://github.com/heralddi/n400-surprisal-parts#results) · [The two fits that differed](https://github.com/heralddi/n400-surprisal-parts#reproduction-of-aurnhammer-and-frank-2019)

**Does context change how a model interprets quantifiers?** I wrote 64 paired English–Mandarin scenarios. On 16 English scope items, Qwen2.5-0.5B scored 8/16 under summed log probability. It chose the “different for everyone” continuation every time, and that option was shorter in tokens on 14 of the 16 items. [Materials and results](https://github.com/heralddi/enzh-quantifier-eval#results)

**How do listeners interpret an unexpected construction?** I built a Rational Speech Act model of the English expression *I hope what will happen*. The model lets a listener jointly infer the speaker’s linguistic background and intended meaning. I worked out which assumptions a judgment study could distinguish. [Model](https://github.com/heralddi/rsa-hope-wh) · [Proposed study](https://github.com/heralddi/rsa-hope-wh/blob/main/notes/study_design.md)

### Other work

- **Minimal pairs.** I compare a model’s ability to rank two sentences with its ability to judge each one individually, using n-gram baselines on 5,000 BLiMP pairs. [Evaluation and results](https://github.com/heralddi/minimal-pairs/blob/main/RESULTS.md)
- **Dependency parsing.** For a course project, I built a graph-based parser in PyTorch to test how much syntactic structure gold morphosyntactic features recover in Czech and English. [Project and report](https://github.com/heralddi/morphosyntax-only-parsing)
- **Technical writing.** I write API documentation professionally. For a retrieval experiment, I wrote a 15-page sample API documentation set and tested how well three search methods found the section that answered each question. [Writing sample and evaluation](https://github.com/heralddi/rag-docs-assistant#the-sample-corpus)
