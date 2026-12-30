# Geographical_Topic_Analysis
A project of exploratory study focuses on climate change discourse on Reddit using topic modelling and geoparsing applications.

# Climate Change Discourse on Reddit: Topic and Geographic Analysis

MSc GeoAI unit coursework, University of Bristol (2026).

## Questions
What topics dominate Reddit climate change comments, and how do
they relate to the places mentioned?

## Data
Kaggle Reddit Climate Change dataset (comments to 1 September 2022).
I used the first of 64 partitions (77,872 comments). Data not included.

## Method
1. Sampling and cleaning with Dask and pandas
2. Place extraction with spaCy named entity recognition
3. Geocoding with geonamescache
4. LDA topic modelling with gensim
5. Comparing dominant topics by country

## Findings
- Topics included science, energy, politics and transport,
  with considerable overlap.
- The US appeared most often among matched places.

## Limitations
- The sample is not random.
- Matching used city names only, so some names match several
  countries and many country mentions are missed. Country
  results are exploratory.
- Mentioned places are not users' locations.
- Some topics are hard to interpret.

## AI use
ChatGPT was used for brainstorming, debugging and code structure,
and Grammarly for grammar checking.
