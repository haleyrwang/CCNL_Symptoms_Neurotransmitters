# Unthresholded brain loadings

Loadings are Pearson correlations between each brain feature and the clinical (or cognitive)
composite score of the corresponding latent component (LC), with signs oriented as in Figures 1 and 2.
ci_lower and ci_upper are 95% percentile bootstrap confidence intervals (5,000 resamples).
stable is True when the absolute loading exceeds half the width of its 95% confidence interval
(|loading| > (ci_upper - ci_lower) / 2), the criterion used to define stable loadings in Figures 1, 2, S1 and S2.
Because percentile intervals are not always symmetric around the loading, a small number of features
are flagged as stable although their percentile interval includes zero, or the reverse.

*_edge_loadings.csv: 23,220 RSFC edges (Schaefer 200 parcels, 17 networks, plus 16 Tian subcortical parcels).
*_network_loadings.csv: all 171 network pairs (Figure S1). n_edges and n_stable count all and stable edges;
mean_stable and sd_stable summarize stable edges only and are empty when a pair has no stable edges;
z_sq is the z-score of the squared mean loading across network pairs, and shown_in_figure marks z_sq > 1.
*_regional_loadings.csv: cortical thickness of 68 Desikan-Killiany regions and 16 subcortical volumes (Figure S2).
