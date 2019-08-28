<img src="https://campkels.pythonanywhere.com/static/header.png" width="350">

## CALBAMADASHIAN! Model Info

#### Basic Description
Implemented model to predict authorship is a simple Naive Bayes classifier trained solely on words used in Tweets by the 3 accounts. Repeated testing shows the model has ~85% accuracy. 

#### Approach

##### Exploratory Analysis
Light analysis was performed to explore provided data and identify patterns. Distributions of _retweet_count_ by author suggested limited predictive power beyond Obama's huge numbers. Light pattern of life analysis was performed by parsing out _hour_ and _weekday_ information from the Tweet timestamp. Again, Obama was the only account to have a noticeable pattern. Decided to only model using text features since it is simpler, more generalizable, and easier for an end user. Additional variables would likely have the most effect on predicting Obama Tweets, which are already fairly distinct just by the words used. 

##### Addressing Unbalanced Classes
Exploratory analysis revealed that we had more Tweets for Calvin and Kim than we did for Obama.  



- undersampling to address unbalanced classes
- kept RT's
- Better tokenization/feature engr for emojis
 




Information about the final model here.
