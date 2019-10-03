We evaluate models based on `Top5uptoD` relevance ranking, assuming that each publication contains `D <= 5` datasets.
This approach prioritizes _precision_ and take into account a variable number of datasets per publication.

In the case of `D = 3` datasets, if the Top4 contains all 3 datasets then nothing beyond the 3rd ranked item will be considered relevant.
In other words, this approach does not penalize relevance past discovering all D corpora in the rank-ordered results.
If all D datasets do not appear in the Top5, the ranking reverts back to a _Top5 error_.

To illustrate the relevance ranking, see:
![Relevance Up To D](https://github.com/Coleridge-Initiative/rclc/blob/master/docs/uptod.png)

If possible with the modeling approach, each predicted dataset should be accompanied by an estimate for the uncertainty of that prediction.

Notebooks used to evaluate models must calculate these two metrics for each publication, along with the aggregate rate of correct datasets appearing in the `Top5uptoD` entries across all publications in the corpus.