# Thinc Roadmap

## ✅ To dos

The following classes and functions are the main things still outstanding.

- [ ] **LSTM and GRU classes**: Variable length sequences should be handled by concatenating short inputs to make the batch "square". Sequence lengths should be used to zero the states at sequence transitions.
- [ ] **Convolutions**: This is less of a priority than it would be in image-focused libraries.
- [ ] **`memoize` function:** especially over word types
- [ ] **Attention mechanisms**
- [ ] **GPU support**: check and optimise
- [ ] Use pip for model installation and export
- [ ] Benchmarks, especially on CPU
- [ ] Heuristics for hyperparameter recommendation, e.g. recommend network width based on number of training examples
- [ ] More data sets