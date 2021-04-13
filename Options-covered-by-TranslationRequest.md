Discussion happens at [Options covered by TranslationRequest #89](https://github.com/browsermt/bergamot-translator/issues/89).

This page documents the draft of intended options passed by the client/consumer (extension) to the translation-engine at bergamot-translator. This will eventually be moved to the documentation through sphinx.

## Options List

```yaml
alignment: true # true | false
alignment-threshold: 0.2f # Float value
quality-scores: false # true | false
quality-score-type: free # free | expensive
concat-strategy: faithful # faithful | space 
sentence-mappings: true | false 
```

## Documentation

1. `alignment`: Set to true to return alignment, false to not.
2. `quality-scores`: Set to true to return quality-scores, false to not. 
3. `alignment-threshold`: Alignment threshold dictates which values to filter to make what would be a dense alignment matrix into a sparse representation, making it easily consumable for the client. A value of 0.0f means do not filter out any, 0.2f is default. 1.0f provides argmax among all the alignments for each token.
4. `quality-score-type`: Different types of quality score (free, expensive) subject to change. Defaults to free.
5. `concat-strategy`: Faithful to source text or simply concatenate by space.
6. `sentence-mappings`: Packs optional sentence boundary information, matching one to one in source and target for possible uses downstream.