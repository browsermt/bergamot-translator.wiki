Discussion happens at [Options covered by TranslationRequest #89](https://github.com/browsermt/bergamot-translator/issues/89).

This page documents the draft of intended options passed by the client/consumer (extension) to the translation-engine at bergamot-translator. This will eventually be moved to the documentation through sphinx.

## Options List

```yaml
alignment: true # true | false
alignment-threshold: 0.2f # Float value
quality: false # true | false
quality-score-type: free # free | expensive
concat-strategy: faithful # faithful | space 
```

## Documentation


1. `alignment-threshold`: Alignment threshold dictates which values to filter to make what would be a dense alignment matrix into a sparse representation, making it easily consumable for the client. A value of 0.0f means do not filter out any, 0.2f is default. 1.0f provides argmax among all the alignments for each token.
2. `quality-score-type`: Different types of quality score (free, expensive) subject to change.
3. `concat-strategy`: Faithful to source text or simply concatenate by space.