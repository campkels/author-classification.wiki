<img src="https://campkels.pythonanywhere.com/static/header.png" width="350">

## CALBAMADASHIAN! Model Info

#### Basic Description
Implemented model to predict authorship is a simple Naive Bayes classifier trained solely on words used in Tweets by the 3 accounts. Repeated testing shows the model has ~85% accuracy. 

Most predictive words for each author are below:
<br>
<img src="https://campkels.pythonanywhere.com/static/ImpFeatures.JPG" width="350">
<br>

This baseline model was implemented in the CALBAMADASHIAN! tool as a proof of concept. The approach taken and potential avenues to improve performance are discussed below.   

#### Approach

##### Exploratory Analysis
Light analysis was performed to explore provided data and identify patterns. Distributions of _retweet_count_ by author suggested limited predictive power beyond Obama's huge numbers. Light pattern of life analysis was performed by parsing out _hour_ and _weekday_ information from the Tweet timestamp. Again, Obama was the only account to have a noticeable pattern. Decided to only model using text features since it is simpler, more generalizable, and easier for an end-user. Additional variables would likely have the most effect on predicting Obama Tweets, which are already fairly distinct just by the words used. 

##### Addressing Unbalanced Classes
Exploratory analysis revealed that we had more Tweets for Calvin and Kim than we did for Obama. To address this before training the model, I decided to undersample Calvin and Kim to match Obama's sample. I did some cross-validation on the sampling to ensure stabilization of the model. Additional testing on sample sizes and/or creating synthetic Obama tweets could be used to ensure classification is robust.     

##### Addressing Unbalanced Classes

- kept RT's
- Better tokenization/feature engr for emojis
 




Information about the final model here.
