# DS4C: Data Science for COVID-19 in South Korea

**Jerry Bao** · April 2026 · [View report (PDF)](main.pdf)

## 1 Introduction

In this exploratory data analysis report, we will be analyzing the DS4C dataset [\[1\]](#ref-1). The DS4C dataset contains comprehensive temporal, geospatial, and demographic data related to COVID-19 in South Korea from the year 2020.

This report is structured into 3 main topics:

### 1.1 Characterizing Seoul’s Administrative Districts

Seoul is both the capital of South Korea and the most populous South Korean city, making it an important population hub to study. Thus, we will first investigate features that characterize the COVID-19 risk profile of various administrative districts of Seoul. This investigation will involve pairwise visualization of features and dimensionality reduction to extract derived features that can capture most of an administrative district’s risk profile information.

### 1.2 Geospatial Analysis: Infection Hotspots

As a bird’s-eye-view analysis of South Korea’s COVID-19 situation, we will identify South Korea’s geographical COVID-19 hotspots using kernel density estimation and clustering. Kernel density estimation will give us a smooth and intuitive geographical visualization of infection occurrences, while clustering analysis will give us concrete geographical locations of COVID-19 hotspots.

### 1.3 Search Trend Analysis

Finally, we will take a look at a lesser-investigated sociological pattern associated with COVID-19—the internet search interest for related keywords. Through time series visualizations, we will investigate the dynamics of the public attention to COVID-19 and whether or not the public attention lines up with the reality on the ground.

## 2 Characterizing Seoul’s Administrative Districts

### 2.1 Pair Plotting

We investigate derived features for 16 administrative districts within the Seoul region. Here are the 6 features:

1. `elderly_population_ratio`: The percentage of the population who are elderly. This is an important variable because elderly people are especially at risk from COVID-19.
2. `academy_ratio`: A relative measure of the prevalence of private tutoring centers in the area. The unit of measurement was not provided in the data card. This variable serves as a proxy for the youthfulness, economic development level, and education prioritization of the district.
3. `avg_length_of_stay`: The average length of a COVID-19 patient’s stay at a treatment facility in the district, measured in days. This is an interesting variable since higher values potentially signal greater recovery difficulty, but may also reflect greater healthcare capacity.
4. `infections_per_capita`: The number of COVID-19 infections per capita over the measurement time window.
5. `overseas_infections_per_capita`: The number of COVID-19 infections per capita over the measurement time window attributed to overseas sources.
6. `population_density_tier`: Low, medium, and high correspond to the bottom, middle, and top third of population densities among the measured administrative districts in the Seoul area.

See [Figure 1](#figure-1) for the pairs plot of these 6 key features. From the pairs plot, we make the following notable observations:

- There seems to be a moderate positive correlation (0.521) between elderly population ratio and the average length of treatment facility stays. This is in line with the fact that the elderly are considered higher risk with respect to COVID-19 and may require longer recovery periods. On the other hand, there seems to be a moderate negative correlation (-0.430) between average length of treatment facility stays and academy ratio (a youth population indicator).
- There seems to be a positive relationship (correlation 0.663) between overseas infection rate and academy ratio, and a negative relationship (correlation -0.451) between overseas infection rate and elderly population ratio. This suggests that overseas infection rate may be higher in places with a higher distribution of youths.
- Academy ratio and elderly population ratio have a negative correlation (-0.612). This is not very surprising; academy ratio signals a more youth-skewed population while elderly population ratio signals a more elderly-skewed population.
- Population density potentially has a positive relationship with infections per capita and average length of treatment facility stays, and potentially has a negative relationship with overseas infections per capita. However, note that any such relationship is likely weak at best, since the medians of the box plots are close together.

<a name="figure-1"></a>

<p align="center">
  <a href="figures/01-district-pairs.png"><img src="figures/01-district-pairs.png" alt="Pairwise distributions and correlations for six features across 16 Seoul districts"></a><br>
  <strong>Figure 1:</strong> Pairs plot of the 6 key features. Note: The diagonal contains histograms/bar graphs whose y-axes are counts, not densities.
</p>

### 2.2 Dimensionality Reduction

We conduct dimensionality reduction on the 6 aforementioned hand-picked variables to search for lower-dimensional representations that can capture much of the information of the original variables. Thus, Principal Component Analysis (PCA) is a natural tool for us. Note that because `population_density_tier` was actually derived from a continuous variable, `population_density`, we shall use `population_density` for PCA instead (PCA interacts better with continuous features).

<a name="figure-2"></a>

<p align="center">
  <a href="figures/02-scree-plot.png"><img src="figures/02-scree-plot.png" alt="Share of variance explained by each of the six principal components"></a><br>
  <strong>Figure 2:</strong> Scree plot
</p>

The scree plot is given in [Figure 2](#figure-2). Note that the elbow of the graph occurs at component 3, and the first 3 components explain the vast majority of the variance (>80%). Thus, our 6 original features modeling COVID-19 risk profiles for administrative regions can be approximated using only 3 dimensions.

Using [Figure 3](#figure-3), let us take a closer look at the coefficients of each original variable within the linear combination of each principal component. Our goal is to interpret the first 3 principal components.

<a name="figure-3"></a>

<p align="center">
  <a href="figures/03-pca-coefficients.png"><img src="figures/03-pca-coefficients.png" alt="Table of coefficients for six standardized features in PC1 through PC6"></a><br>
  <strong>Figure 3:</strong> The coefficients of the original variables in each principal component.
</p>

For PC1, we note that it is positively correlated with `academy_ratio` and `overseas_infections_per_capita`, and negatively correlated with `elderly_population_ratio` and `avg_length_of_stay`. We note:

- `academy_ratio` indicates a more youth-skewed population
- Younger people tend to travel more
- `elderly_population_ratio` indicates a more elderly-skewed population
- `avg_length_of_stay` may correlate with `elderly_population_ratio` due to higher COVID-19 recovery times

Thus, it is plausible that PC1 approximates overall youthfulness of the population.

For PC2, note that it is positively correlated with `infections_per_capita` and `population_density`, and negatively correlated with `elderly_population_ratio` and `avg_length_of_stay`. Considering that the elderly tend to live outside of commercial urban cores, PC2 is plausibly indicative of higher urban density areas with higher infection rates.

For PC3, we  note that it is positively correlated with `population_density` and negatively correlated with `elderly_population_ratio` and `infections_per_capita`. PC3 is plausibly indicative of higher urban density areas with lower infection rates.

For completeness, we visualize the PC1 + PC2 projection in [Figure 4](#figure-4) and the variable factor map in [Figure 5](#figure-5).

<a name="figure-4"></a>

<p align="center">
  <a href="figures/04-pca-projections.png"><img src="figures/04-pca-projections.png" alt="Seoul districts projected onto the first two principal components"></a><br>
  <strong>Figure 4:</strong> PCA projections
</p>

<a name="figure-5"></a>

<p align="center">
  <a href="figures/05-variable-factor-map.png"><img src="figures/05-variable-factor-map.png" alt="Feature directions in the plane of the first two principal components"></a><br>
  <strong>Figure 5:</strong> Variable Factor Map
</p>

## 3 Geospatial Analysis: Infection Hotspots

### 3.1 Kernel Density Estimation Visualization

Consider the map of South Korea shown in [Figure 6](#figure-6).

<a name="figure-6"></a>

<p align="center">
  <a href="figures/06-south-korea.png"><img src="figures/06-south-korea.png" alt="South Korea with provincial boundaries and major cities"></a><br>
  <strong>Figure 6:</strong> Map of South Korea
</p>

We create a kernel density estimation plot by projecting each infection report into UTM coordinates with a circular Gaussian kernel, then reprojecting the result back into longitude-latitude coordinates for map visualization. The result is given in [Figure 7](#figure-7).

A qualitative eye test of [Figure 7](#figure-7) suggests 2 major infection hot-spots—Seoul and Daegu. Interestingly, despite Seoul being a more major population center, Daegu’s infection density seems to be significantly higher.

### 3.2 Clustering Analysis with DBSCAN

Because we are searching for infection hotspots, density-based clustering is a natural tool to use. We thus use the DBSCAN clustering method. We choose its tuning parameters based on interpretability—we will consider a point to be a core point in a cluster if there are 200 recorded infection cases within 30 kilometers of the point. Such a high infection density (within the given time window) suggests a pandemic hotzone.

<a name="figure-7"></a>

<p align="center">
  <a href="figures/07-infection-density.png"><img src="figures/07-infection-density.png" alt="Kernel density map of reported COVID-19 cases near Seoul and Daegu"></a><br>
  <strong>Figure 7:</strong> Kernel density estimate visualization
</p>

Running the DBSCAN algorithm returns the clustering visualization given in [Figure 8](#figure-8).

<a name="figure-8"></a>

<p align="center">
  <a href="figures/08-dbscan-clusters.png"><img src="figures/08-dbscan-clusters.png" alt="DBSCAN clusters near Seoul and Daegu, with centroids and unclustered cases"></a><br>
  <strong>Figure 8:</strong> DBSCAN cluster map
</p>

[Figure 8](#figure-8) confirms our earlier suspicions that there are 2 primary infection hotzones—one near Seoul and one near Daegu. Moreover, there were 5232 recorded cases in the Daegu cluster compared to the 890 in the Seoul cluster, in line with our earlier counterintuitive observation that Daegu appears to be a higher intensity infection hotzone despite having a significantly lower population than Seoul.

The Seoul cluster centroid is located within 1.5 km of the National Museum of Korea while the Daegu cluster centroid is located within 1.5 km from the Daegu 83 Tower [\[2\]](#ref-2).

## 4 Search Trend Analysis

### 4.1 Autocorrelation Analysis

[Figure 9](#figure-9) gives a brief visualization of the internet search interest of three keywords over time.

<a name="figure-9"></a>

<p align="center">
  <a href="figures/09-search-interest.png"><img src="figures/09-search-interest.png" alt="Search interest in coronavirus, pneumonia and cold over time on a logarithmic scale"></a><br>
  <strong>Figure 9:</strong> Search interest by keyword
</p>

A quick observation—although “coronavirus” dominates, the overall temporal shapes (rises and dips) of the three curves seem to be quite similar.

We now perform autocorrelation analysis on the three keywords by computing their autocorrelations across different temporal lags. See [Figure 10](#figure-10) for the results.

<a name="figure-10"></a>

<p align="center">
  <a href="figures/10-autocorrelation.png"><img src="figures/10-autocorrelation.png" alt="Autocorrelations of the three search terms at lags of one to ten days"></a><br>
  <strong>Figure 10:</strong> Autocorrelation graph
</p>

The primary observation is that the keyword “coronavirus” has higher autocorrelation than the keywords “pneumonia” and “cold” across all temporal lag values. This suggests that search interest in “coronavirus” is significantly more temporally structured and thus relatively less volatile in the short-term compared to “cold” or “pneumonia”. Indeed, the high autocorrelation of “coronavirus” suggests that its search interest would be poorly modeled by an IID random variable across time.

### 4.2 Sentiment vs Reality

We now compare 3 variables: 1) time, 2) online search interest in the term “coronavirus”, and 3) the daily number of COVID-19 cases. Furthermore, we annotate the graph with the timeline of several major South Korean government policies enacted during this timeframe. See [Figure 11](#figure-11).

<a name="figure-11"></a>

<p align="center">
  <a href="figures/11-search-and-cases.png"><img src="figures/11-search-and-cases.png" alt="Coronavirus search interest and daily confirmed cases alongside government policy dates"></a><br>
  <strong>Figure 11:</strong> Search interest vs reality
</p>

Key Observations:

- Interestingly, the 2 major peaks in COVID-19 search interest happened before the peak of daily infections, indicating a difference between public perception and the true state of COVID-19 at the time. Moreover, search interest in COVID-19 actually decreased rapidly during the peak of infection.
- The strong distancing policy began at the peak of South Korean COVID-19 infections. Daily COVID-19 infections quickly decreased following several government policies implemented around this time.
- The highest Infectious Disease Alert level (Red) happened just after the second major peak in “coronavirus” search interest. It would be interesting to investigate whether public perception during that time drove this policy to be implemented, or if there was another confounding causal variable driving both.

## 5 Appendix

### 5.1 Transforming the dataset

Here, we discuss some necessary preprocessing steps to handle the formatting of the data used for this report.

Firstly, several crucial features such as population density were missing from the dataset. As a result, these features needed to be sourced from external datasets. As another example, the GeoJSON file used to construct the South Korean map borders did not contain information about cities. Thus, the major cities and their coordinates needed to be sourced from external datasets in order to be plotted.

In addition, the primary dataset was actually composed of many separate tables, posing linkage challenges. Foreign keys were required to be discovered before joining the tables in order to bring all relevant features into one table. For example, producing the 6 aforementioned features for characterizing Seoul administrative regions required transforming and integrating features from 3 separate tables, as well as an extra external data source.

### 5.2 Transforming dataset values

Here, we discuss some necessary transformations to the dataset’s values.

- For the geospatial KDE and clustering, the infection points were first projected to UTM coordinates prior to the KDE and clustering algorithms. This was to prevent distance calculations from being distorted by longitude-latitude coordinates.
- Due to the differences in search magnitude between the keywords, the y-axis of the “Search Interest Over Time” graph required a log scale transformation for meaningful visualization.
- Several aggregates such as sums and averages were required to engineer features for characterizing Seoul’s administrative regions. Per capita features were created by dividing by averaged floating population counts.
- Daily infection numbers were produced by subtracting cumulative confirmed cases on consecutive days.

## References

<a name="ref-1"></a>

\[1\] [Data Science for COVID-19 (DS4C)](https://www.kaggle.com/datasets/kimjihoo/coronavirusdataset/data), 2020.

<a name="ref-2"></a>

\[2\] Google. [Google Maps](https://www.google.com/maps), 2026.
