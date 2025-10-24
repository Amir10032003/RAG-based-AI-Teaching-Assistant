# How to use this AI Teaching assistant on your own data
## step 1- collect your videos
Move all your video files to videos floder

## step 2- convert to mp3
convert all the videos files to mp3 by running video_to_mp3

## step 3- convert
convert all the mp3 files to json by running mp3_to_json

## step 4- convert the json file to vectors
Use the file preprocess_json to convert files to dataframe with Embeddings and save it a joblib pickle

## step 5- prompt genration and feeding to LLM
Read the joblib file and load it into the memory. Then crerate a relevant prompt as per the user query and feed it to the LLm

