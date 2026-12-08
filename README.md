# Predicting Top Music Hits Using BERT


Final project for Berkeley MIDS class w266 where we utilized a Spotify dataset and analyzed various songs' lyrics and their music metadata from 2000–2020 and predicted whether the song would be a top hit on the Billboard Weekly Hot 100 charts. Group members include Sumedh Shah, Kanika Mahajan, and Natali Ojeda Meneses. Idea and primary data science work done by Sumedh Shah.


## Abstract
Music evolves over time, and understanding what makes a song popular is challenging. Identifying which lyric and audio signals are associated with chart success could help the music industry with tasks like prioritizing releases and tracking shifts in listener taste. This project feeds chunks of song lyrics and music metadata into a fine-tuned BERT model to predict whether a song becomes a hit on the Billboard Weekly Hot 100, and measures how much lyrics contribute compared to metadata. BERT achieved the best F1 and accuracy, with lyrics carrying most of the signal. Retraining on newer songs over time could help track how the sound of popular music evolves.

## Data

- Spotify songs, lyrics, and audio metadata, 2000–2020; labels from the Billboard Weekly Hot 100. Only ~20% of songs are hits.
- Temporal split, not random: pre-2017 for training, 2017–2020 for testing, to avoid leaking future songs into training.
- Features: lyrics, audio metadata (danceability, energy, valence, acousticness, speechiness, loudness, tempo, duration, genre), a "star" variable for artists with a previous hit, and non-lexical vocables ("lalala", "ooh") — which prior work dropped, but which carry signal here.

## How it works

Lyrics are scored against two baselines first — Naive Bayes and logistic regression on TF-IDF lyrics + metadata (hits oversampled to 40/60 in training only). The main model is fine-tuned BERT-base: no text preprocessing, since BERT needs the full context, and lyrics split into 250-word chunks with 50-word overlap because BERT caps at 512 tokens. In the lyrics+metadata run, each chunk is prepended with the song's metadata as text, followed by a `[SEP]` token. Chunk probabilities are combined with an OLS regression into one song-level probability, with a 0.4 cutoff chosen from the accuracy/F1 tradeoff on the test set (see note under Results).

![Lyric chunking: 250 words per chunk, 50-word overlap, metadata prepended as text](assets/bert_chunking.png)

*Lyric chunking. BERT caps at 512 tokens, so long lyrics are split into 250-word chunks with 50 words of overlap, and each chunk is scored separately. The overlap keeps context from being cut mid-phrase.*

![From chunks to one song-level prediction: per-chunk probabilities combined by OLS regression](assets/bert_aggregation.png)

*Chunk aggregation. Each chunk gets its own hit probability, and an OLS regression weights them into a single song-level probability. A cutoff of 0.4 — chosen from the accuracy/F1 tradeoff, not the default 0.5 — decides hit vs. non-hit. Probabilities shown are an illustrative example, not a real song from the test set.*

## Results

Fine-tuned BERT achieved the best F1 (0.36) and accuracy (87.9%). Naive Bayes lagged far behind (F1 0.04). Logistic regression came close on F1 (0.34) but had much lower accuracy (72.9%, below the ~80% of always predicting "non-hit"). With only ~20% hits, F1 is the more honest measure. Lyrics carried most of the signal; audio metadata added a modest lift (+2.9 F1 points for fine-tuned BERT, +6 for logistic regression).

- Lyrics carried most of the signal — metadata added only 0.8 points of F1.
- In the logistic regression importances, the top 79 variables were all lyrics; the top metadata variables were non-lexical vocables, then loudness and the star variable.

**Note:** The 0.4 cutoff was chosen from test-set accuracy/F1 curves as a balance between the two (F1 alone peaks near 0.2), so reported scores are slightly optimistic.

## Reports

- [Final report (PDF)](reports/Top_Music_Hit_Classification_Using_BERT_FINALREPORT.pdf)
  
# Project Organization

    ├── LICENSE
    ├── README.md          <- The top-level README describing the project aims
    ├── data
    │   ├── raw            <- Data from third party sources.
    │   ├── interim        <- Intermediate data that has been transformed.
    │   └── processed      <- The final, canonical data sets for modeling.
    ├── notebooks          <- .ipynb notebooks. 
    ├── references         <- Data dictionaries, manuals, and all other explanatory materials.
    ├── reports            <- Generated analysis as HTML, PDF, LaTeX, etc.
    └── src                <- Source code for use in this project.
        └── data           <- Scripts to download or generate data


Repository structured based on [cookiecutter data science](https://drivendata.github.io/cookiecutter-data-science).
