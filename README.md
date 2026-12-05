# Popular Spotify Music
This is a project for DSC 80 at UCSD, where I analyze Spotify music data.


## Introduction to the Dataset

In this research analysis, I will be looking into Spotify music data. I will be looking into my question, and utilizing the dataset entitled, Spotify Music Tracks. In this dataset provided, there are two different csv files in this dataset, music_tracks.csv, and artists.csv. These datasets have information about audio features of songs, artists, popularity, genres, and the names of tracks.

The question that I've decided to focus on looking into for this project is:

# Is an artist more likely to be popular if they sing in a specific genre, and does the presense of certain audio features in a song indicate if an artist is more likely to be popular?

I think that this question is personally interesting to me, as I love music, and am quite interested in the details as to why a certain artist or genre might have more popularity. For a more widespread interest, I think that one should be interested in this question, as it could be used by people who want to get into making music. This information could point a person to what genre or what elements they might want to include in their own music, or potentially a label to see what they might want to focus on using with their artists.

In order to research and look into this question, I will first describe the different datapoints in this dataset. In the artists csv file, there are 1162095 rows, and 5 columns. In the music_tracks csv file, there are 114000 rows, and 22 columns. The names of columns that are relevant to my question include popularity in both csv files, genres in the artists csv, and the variety of different audio features, such as explicit, danceability, valence, tempo, and key.

Those columns that I've chosen all represent different things, explicit is whether or not a song has swear words or other explicit content, danceability is how danceable the song is, valence is the mood of the song, tempo is how fast or slow a song is, and key is what key a song is written in which impacts the sounds of different notes.

Now, I'll move onto analyzing the dataset

## Data Cleaning and Exploratory Data Analysis

In order to utilize these csv files in order to properly answer the question, I first cleaned the data.

### Steps I took to clean the data

I loaded the csv files, and wanted to combine them both into one, so further analysis would be easier. The first thing I noted were the popularity columns in both files. I renamed them in order to give them more explicit column names, but also as a way to make merging simpler. For the artists dataframe I renamed it artist_popularity, and for the music_tracks csv I renamed it track_popularity. Then I change the name of the "name" column in the artists dataframe, so it will match the music_tracks dataframe. So, name became artists. After, I noticed that the music_tracks had a column called Unnamed: 0, so I dropped that.

I then wanted to look for missing values in the two dataframes. I learned that the music_tracks dataframe has 4 columns with missing values, and the artists has 2. Now I had to clean the two dataframes before i could merge.

As I was going to merge on artist, I had to get rid of the missing rows that had no artist name in both of the dataframes. So, I dropped those as well. I then dropped the missing follower rows too. Looking at the final column with substantial missing values, it's the tempo column. As there are 22114 missing tempo values, I will not drop these as they could have a large impact on the data, by getting rid of so many artists. It could change the overall averages, and I think it would be best to keep them, despite them being missing.

After that, keeping my question in mind, I have dealt with missingness and have dealt with, or don't have to adjust any information in the columns. But, before I merge, I had to make sure that I can merge on artists, so I want to make sure the names of different artists were dealt with, so I made sure to remove any odd spacing. Then I saw that some artists names are in lists, and so had to figure out a way to expand those to their own rows. I decided to use .explode(). This does create a limitation though, songs are repeated multiple times depending on how many artists there are. This could impact further analysis, so I wanted to keep this an explicit acknowledgement. After I figured that out and implemented it, I merged the two dataframes. I used a left merge, as in my project I'm going to be using audio features in analysis instead of simply mainly artists, so losing out on some artists would have a less negative impact on my data, rather than losing out on different audio features.

Here are the first five rows of the final cleaned and merged dataframe that will be used for the rest of the analysis.

| track_id               | artists           | album_name                                             | track_name                 |   track_popularity |   duration_ms | release_date   | explicit   |   danceability |   energy |   key |   loudness |   mode |   speechiness |   acousticness |   instrumentalness |   liveness |   valence |   tempo |   time_signature | track_genre   | id                     |        followers | genres                                                                                   |   artist_popularity |
|:-----------------------|:------------------|:-------------------------------------------------------|:---------------------------|-------------------:|--------------:|:---------------|:-----------|---------------:|---------:|------:|-----------:|-------:|--------------:|---------------:|-------------------:|-----------:|----------:|--------:|-----------------:|:--------------|:-----------------------|-----------------:|:-----------------------------------------------------------------------------------------|--------------------:|
| 5SuOikwiRyPMVoIQDJUgSV | Gen Hoshino       | Comedy                                                 | Comedy                     |                 73 |        230666 | 1974           | False      |          0.676 |   0.461  |     1 |     -6.746 |      0 |        0.143  |         0.0322 |           1.01e-06 |      0.358 |     0.715 |  87.917 |                4 | acoustic      | 1S2S00lgLYLGHWA44qGEUs | 852637           | ['j-acoustic', 'j-pop', 'j-rock', 'japanese singer-songwriter']                          |                  66 |
| 4qPNDBW1i3p13qLCt0Ki3A | Ben Woodward      | Ghost (Acoustic)                                       | Ghost - Acoustic           |                 55 |        149610 | 1995-04        | False      |          0.42  |   0.166  |     1 |    -17.235 |      1 |        0.0763 |         0.924  |           5.56e-06 |      0.101 |     0.267 |  77.489 |                4 | acoustic      | 142VT1MtWzaD13CnOiKFDn |  11874           | ['acoustic chill', 'viral pop']                                                          |                  53 |
| 1iJBSr7s7jYXzM8EGcbK5b | Ingrid Michaelson | To Begin Again                                         | To Begin Again             |                 57 |        210826 | 1973           | False      |          0.438 |   0.359  |     0 |     -9.734 |      1 |        0.0557 |         0.21   |           0        |      0.117 |     0.12  |  76.332 |                4 | acoustic      | 2vm8GdHyrJh2O2MfbQFYG0 | 722496           | ['acoustic pop', 'ectofolk', 'indiecoustica', 'lilith', 'neo mellow', 'pop', 'pop rock'] |                  68 |
| 1iJBSr7s7jYXzM8EGcbK5b | ZAYN              | To Begin Again                                         | To Begin Again             |                 57 |        210826 | 1973           | False      |          0.438 |   0.359  |     0 |     -9.734 |      1 |        0.0557 |         0.21   |           0        |      0.117 |     0.12  |  76.332 |                4 | acoustic      | 5ZsFI1h6hIdQRw2ti0hz81 |      1.53905e+07 | ['dance pop', 'pop', 'post-teen pop', 'uk pop']                                          |                  84 |
| 6lfxq3CG4xtTiEg7opyCyx | Kina Grannis      | Crazy Rich Asians (Original Motion Picture Soundtrack) | Can't Help Falling In Love |                 71 |        201933 | 2018-08-10     | False      |          0.266 |   0.0596 |     0 |    -18.515 |      1 |        0.0363 |         0.905  |           7.07e-05 |      0.132 |     0.143 | 181.74  |                3 | acoustic      | 7h4j9YTJJuAHzLCc3KCvYu | 438860           | ['acoustic pop', 'indie cafe pop', 'neo mellow', 'viral pop']                            |                  71 |




Now, I will move on to a univariate analysis.

### Univariate analysis


<iframe
  src="assets/track_pop.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

This graph shows the popularity of different tracks by count. We see that less tracks are super popular, more are unpopular, or have low popularity ratings.


<iframe
  src="assets/dance_track.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

This graph shows the danceability of different tracks by count. We see from the graphs that songs tend to be quite danceable, tending to have about a 0.575 to 0.7249 danceability score.



Now, I will move onto a bivariate analysis

### Bivariate analysis


I wanted to look at the distribution of different columns in the above dataframe, and so have created a plot.

<iframe
  src="assets/tempo_popularity.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

This plot shows the tempo of tracks by average artist popularity. In this histogram, one can see that there's one bar hen it drops off, then the graph appears to have a bit of an upward curve, then stays quite consistent with the height of the bars, until the tempo range of 205-215. This is a quite fast song at that tempo, so I'd assume that people enjoy fast music.

This next plot shows the tempo by average danceability.

<iframe
  src="assets/tempo_dance.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

This plot shows the tempo of a song by average danceability. I decided to create this plot due to the last one making me think that maybe the faster a song is, the more danceable it is. From this graph we can see my thought was incorrect, the most danceable is at about a tempo of 115-125 beats per minute. Danceability of a song actually decreases with the tempo getting faster and faster. But, slow songs are also quite danceable as seen from the graph.

I will now move onto interesting aggregates.

### Interesting Aggregates

I will be choosing columns to make a pivot table that will help me better understand the data, and I will analyze the results.

<iframe
  src="assets/multi_val.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

This pivot table is showing the average of different audio features such as explicitness, and danceability across all genres, and average artist popularity for the genre. Where there are NaN values, this means that there's no information about a specific feature for a given genre so that the average couldn't be calculated for that feature.

I decided to do this as a pivot table as I feel as though it would give me more information about my overall question. I'm interested in looking at the correlation of different audio features and artist popularity, in relation to genres. I thought that creating a pivot table, look by genre, and getting the average artist popularity would be helpful, and allow me to better understand the data. In my jupyter notebook, I sorted the values by each of the different audio features, and artist popularity to get a deeper understanding of what genres of music might contribute to popularity in different ways. For instance, in some genres, such as white noise, the average values across all columns are low, while artist popularity sits at about 54.27. This points to the genre that an artist makes music in, might contribute to them having more or less popularity, but I need to do more analysis to say definitively. This example is also interesting, as it might mean that we can't predict the popularity of an artist in a genre based off of audio features, but more analysis is needed.

I also exploded genres for this so that I could group by genre properly.

Now, I'll move onto my next part.

## Assessment of Missingness

I'll begin with NMAR analysis of the new, cleaned dataframe.

### NMAR Analysis

In this dataset, in the new cleaned dataframe, there are five columns with missing values, tempo, id, followers, genres, and artist_popularity. I know from checking the missing values in my data cleaning section, that before I merged, that this had the potential to occur due to artists not necessarily finding a match from the artists dataframe to the music_tracks dataframe. These columns having missing values is due to merging. The column that did have missing values before and after the merge, is tempo. Tempo is the only column in the dataframe that could be NMAR. I am not positive if it is, but one case for it to potentially be NMAR is if certain songs have funky beats or rhythms, then the software used to measure song tempo might not have been able to assign a specific tempo. Especially if the beat was changing rapidly, that could be a case for it being NMAR. But, it could have also been a glitch in the collection method of the specific tempo function, and the audio might have been odd, causing the data to be missing. In order to more confidently determine if values in the tempo column are NMAR, then for additional data I would want to have is information about the genres of the missing tempos, and the system used to capture this data, in order to potentially see if the missing data is MAR. As of right now with the information I have, I can't assign it NMAR.

Next, I'll look at missingness dependency.

### Missingness Dependency

For choosing a column to better understand its missingness, the one that popped out was tempo column, with as previously stated, 22114 missing values. For all columns in music_tracks that were missing values, there was also 1 missing value in the artists row, 1 in album_name, and 1 in track_name. Before I began to attempt to better understand the tempo column missing values, I looked at the row with the missing values for artists, album_name, and track_name. I saw that those all belonged to the same row. As I saw that, I wrote this down in my juptyr notebook, as I was assessing its missingness.

I can see from checking the missing row for each, artists, album_name, and track_name that they're all missing values in the same row. As it's only one row having these errors, I'm unable to definitively determine the specific type of missingness for them, but if I had to guess, I would say the values are probably MCAR. The reason they're gone might be a data collection glitch for that one row. But, I would need furthur information about the collection process to say for certain.

Now, moving onto my analysis of tempo. I performed many different permutation, and TVD tests, in order to try and see if the tempo column was dependent on different columns. I got a p value of 0.0 for every column I tried, which included danceability, track_genre, explicit, time_signature, key, energy, release date, valence, duration_ms, loudness, and speechiess. This shows that tempo is dependent on different columns.

The plot below shows the distribution of the permutation test for danceability, where I got a p value of 0.0.

<iframe
  src="assets/perm_dance.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

This graph shows that there is some dependency on danceability for the missing values in tempo.
Unfortunately, this graph only displays right sometimes, I'm not sure why, I've tried to fix its display multiple times, so a disclaimer in case it's showing the same graph as below.

But, when I performed a permutation test on mode, I got a p value of 1.0, which potentially means that there is no relation with missing values in tempo, and mode.

<iframe
  src="assets/perm_mode.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

In the above graph, one can see mode being a roughly normal distribution. As I stated in my notebook, for tempo, as we can see, the missingness seems like it depends on other columns in the dataset, which points to it being MAR. But with mode having a p value of 1.0, this gives some uncertainty to the dependentness on all the columns. From all of the tests, I can't say definitively that missingness doesn't depend on the other values, making it potentially not NMAR but it still could be. I can't say it's not dependent, but the analysis points to it being MAR, with the sheer amount of different columns whose p values I got 0.0 for, but mode having a p value of one, does give some uncertainty, due to the unrelatedness.

Now let's move onto hypothesis testing.

## Hypothesis Testing

For my hypothesis test, I will be testing for the following hypotheses:
##### Null Hypothesis: There is no statistical difference for the popularity of a track, comparing genres.
##### Alternative Hypothesis: There is a statistical difference for the popularity of a track, comparing genres.

For my test statistic and significance level, I chose to use the difference between the largest average track popularity by genres, and the smallest for the test statistic, and 0.05 for the significance level. After performing a permutation test, I had the resulting p value of 0.0.

I chose to use track_genre and popularity as that would most directly help me in understanding my hypotheses. I was able to use these, to see the difference between the largest average track popularity by genre and smallest which was outputted as np.float64(57.073). I thought that by using a permutation test, that the difference would allow me to get a probable answer to my hypotheses. I chose 0.05 as it's the standard significance level, and it would be helpful in allowing me to know if my permutation test gave me probable results. I did a permutation test with 1000 runs, and I ended up with a p value of 0.0. Comparing the p value of 0.0 to the significance level, I can reject the null hypothesis, and know that the more probable one is that there is a statistical difference for the popularity of a track, comparing genres due to the p value.

Now, onto framing a prediction problem

## Framing a Prediction Problem

For this project, I've come up with a prediction problem, and decided on what type of analysis I will be doing. I will be using a linear regression model to work at predicting the popularity of a track by using different audio features. 

My baseline model to look into my hypothesis further is a linear regression model. This model will be looking at the popularity of a track, and look at different features such as explicit, danceability, valence, tempo, and key to predict track popularity. To improve the model, I'm going to add more features, such as genre, to see if the model becomes better at predicting popularity. This is linear regression as track popularity is any number between 0-100. I chose to use track popularity, as I believe it relates the most to my overall question of looking into the impact of different audio features on popularity, this time on track popularity. The metric I'm going to use to evaluate my model is mean absolute error, MAE, to minimize empirical risk. I chose MAE, as with this dataset I'm predicting numbers within the range of 0-100, and so with using MAE, I'll know how far my models predictions are from the actual track popularity scores on average.

For information I have at the time of prediction, I have access to all of the different audio features, and genre but I won't know things like the track popularity as that's what I'm trying to predict.

For the 5 genres that I'll choose for this model, I will be using opera, reggae, pop, sad, and minimal-techno.

Now, I'll go onto beginning training a model.

## Baseline Model

I chose to use a linear regression model. For the features in my model, I used explicit, and danceability. Explicit is a nominal feature as the value is either True or False. Danceability is a quantitative feature as a given value could be any number between 0 and 1. Neither is ordinal.

For the encodings, I used OneHotEncoder(), on explicit, and ColumnTransformer() in order to be able to use pipeline. I did not change danceability at all and passed over it. I have achieved an MAE of np.float64(21.701533667958266). As of right now, my MAE is not very close to 0 at all, being closer to 0 would mean that my model is more accurate. As it's further away, this means that my model doesn't calculate the predicted values the best as of right now with a mean absolute error of about 21.7. The model needs some work to get the MAE as close as possible to 0, as that would mean that my model is good, and is much closer to the original data, and good a predicting track popularity.

## Final Model

For the final model, I still used the same genres. For the columns of the dataframe, I used, explicit, danceability, valence, tempo, key, and track_genre. For the features I added, I used the columns explicit, and danceability to create explicit_dance, and I used valence and tempo to create valence_tempo. I created these as I believed combining the features would allow for the model to more easily predict track_popularity due to seeing more relationships between features. They're good for the data and prediction task as they give more information about the relationships between different features, and I thought would allow for better predictions which we can see with the results was true.

For the modeling algorithm I chose, I chose to use a Random Forest Regression model. I decided on this model as it uses randomness to train a bunch of decision trees, then they use their information to decide on a prediction. I thought that with having many different trees, it would allow my prediction results to improve in comparison with my baseline model. The hyperparameters that ended up performing the best included regressor__criterion for squared_error, regressor__max_depth of None, and regressor__min_samples_split which gave 2. I used GridSearchCV for selecting hyperparameters. I wanted to continue using MAE for figuring out if my new model predicted better, to keep them similar. The overall performance of this model is much better than the performance and prediction of the first model. My baseline MAE was about 21.7, but for my final model was np.float64(7.101507542357977) or about 7.1. That's a 14.6 point decrease of MAE, which is very good. My new MAE is much closer to 0, which means that my new model does a better job at predicting the track_popularity than the baseline model.

Now, I'll move to an analysis of fairness

## Fairness Analysis

For this section, I chose to use the genre of opera for my group x, and minimal-techno for my group y. My evaluation metric I chose is RMSE. My null hypothesis is the model is fair, and the RMSE is the same for opera and minimal-techno. My alternative hypothesis is the model is not fair, the RMSE is higher for opera than minimal-techno. My test statistic was the difference between opera RMSE and minimal-techno, with my chosen significance level being 0.05.

From my test, my resulting p value is 1.0, and as it's larger than 0.05, I fail to reject the null hypothesis. I cannot say for certain that the model is fair, and the RMSE is the same for opera and minimal-techno.

### Short Summary of Project
This project analyzes the Spotify dataset and attempts to get a deeper understanding of the data presented, specifically looking at popularity across the different sections. Thank you so much for reading.
