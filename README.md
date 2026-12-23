# ECAM: Ensemble Clustering from Attention Maps

> **The code lives in the AIDALab organization: [AIDALab-DIMES/ECAM](https://github.com/AIDALab-DIMES/ECAM).**
> This repository is only a pointer to it from my personal profile. Please open issues and pull requests there.

ECAM is an explainer for attention-based text classifiers. I developed it with Fabrizio Angiulli and Fabio Fassetti at DIMES, University of Calabria. It is presented in:

> F. Angiulli, F. De Luca, F. Fassetti. **Attention to those tokens! Ensemble Clustering can explain Attention-based Text Classifiers.** CIKM '26, Rome, Italy. [doi:10.1145/3799682.3839930](https://doi.org/10.1145/3799682.3839930)

## The idea

Attention weights are known to be unreliable as token-importance scores. We argue that they still encode meaningful relationships *between* tokens, and that these relationships can be used to build faithful explanations.

Given a text and a Transformer classifier, ECAM:

1. extracts the attention map of every head in every layer and converts it into a token distance matrix;
2. clusters the tokens of each head with HDBSCAN;
3. combines all the clusterings into a consensus similarity matrix, which records how often two tokens end up in the same cluster;
4. clusters the consensus matrix to obtain the final groups of tokens.

The groups are then ranked by comprehensiveness and sufficiency, and the best one is used as the explanation.

## Results

We compared ECAM with gradient-based and perturbation-based methods, including Integrated Gradients, SHAP, and LIME, using a fine-tuned BERT classifier. On IMDB:

- **Sufficiency** (lower is better): the best cluster outperforms all competitors at every explanation size considered (1% to 5% of the tokens). For the shortest explanations it scores about 0.05, against roughly 0.4 for the other methods.
- **Comprehensiveness** (higher is better): ECAM leads at 1% and shares the lead at 2% and 3%. Its advantage fades for longer explanations.

The paper reports the full evaluation, including SST-2.

## Try it

```bash
git clone https://github.com/AIDALab-DIMES/ECAM.git
cd ECAM
```

The [main README](https://github.com/AIDALab-DIMES/ECAM#readme) covers installation, usage, and the API. The [demo notebook](https://github.com/AIDALab-DIMES/ECAM/blob/main/demo.ipynb) walks through a complete example on a sentiment classifier.

## Citation

```bibtex
@inproceedings{angiulli2026ecam,
  author    = {Angiulli, Fabrizio and De Luca, Francesco and Fassetti, Fabio},
  title     = {Attention to those tokens! Ensemble Clustering can explain Attention-based Text Classifiers},
  booktitle = {Proceedings of the 35th ACM International Conference on Information and Knowledge Management (CIKM '26)},
  pages     = {6860--6865},
  year      = {2026},
  publisher = {ACM},
  doi       = {10.1145/3799682.3839930}
}
```
