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

## Exploratory Data Analysis and Data Cleaning

In order to utilize these csv files in order to properly answer the question, I first cleaned the data.

### Steps I took to clean the data

I loaded the csv files, and wanted to combine them both into one, so further analysis would be easier. The first thing I noted were the popularity columns in both files. I renamed them in order to give them more explicit column names, but also as a way to make merging simpler. For the artists dataframe I renamed it artist_popularity, and for the music_tracks csv I renamed it track_popularity. Then I change the name of the "name" column in the artists dataframe, so it will match the music_tracks dataframe. So, name became artists. After, I noticed that the music_tracks had a column called Unnamed: 0, so I dropped that.

I then wanted to look for missing values in the two dataframes. I learned that the music_tracks dataframe has 4 columns with missing values, and the artists has 2. Now I had to clean the two dataframes before i could merge.

As I was going to merge on artist, I had to get rid of the missing rows that had no artist name in both of the dataframes. So, I dropped those as well. I then dropped the missing follower rows too. Looking at the final column with substantial missing values, it's the tempo column. As there are 22114 missing tempo values, I will not drop these as they could have a large impact on the data, by getting rid of so many artists. It could change the overall averages, and I think it would be best to keep them, despite them being missing.
