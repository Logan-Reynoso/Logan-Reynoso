# Comparing part-of-speech taggers on ambiguous text

For a team NLP project, I prepared evaluation inputs and implemented the tokenization and tagging passes to compare NLTK and Stanford part-of-speech taggers. Giving each tagger the same token sequence made disagreements easier to attribute to tagging rather than differences in preprocessing. The parser and other team components are not part of my contribution here.

A fresh example illustrates the question: “We record the score” versus “The record skips.” The spelling stays the same; the grammatical role changes. A useful follow-up would check each tagger against reference annotations rather than treating agreement as accuracy.

This write-up does not include course code, original evaluation sentences, or model files. The example is illustrative, not a benchmark result.
