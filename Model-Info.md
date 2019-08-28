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

##### Text Processing and Feature Engineering
Basic text processing was performed to prepare the Tweets for modeling. This involved removing URLs, punctuation, capitalization, and stopwords. Tweets were tokenized by space, which was not great for emojis and numbers. Future development should address this, if emojis continue to be treated as words instead of custom features. Hashtags and @mentions were kept in the Tweets and treated like regular words. Tweets were not stemmed or lemmatized, but further testing should see if doing so improves accuracy. Re-Tweets were kept, but should be revisited if project goals are to develop fingerprint of author style. 

Features in the implemented model were simply word frequencies for each term in training corpus. While this was fairly successful due to differences in words used by the authors, additional text features could be tested to better predict authorship. Some possibilities are below (some were tested but not implemented in tool):
* URL features - Indicator, unshorten?
* Punctuation features - Number of [.,!?$], with and without repeats, Number of capitalized letters
* Number features - Indicator, Time vs Price?
* Length features - Number of words, characters
* Emoji features - Indicator, family?, or continue to treat as words

In addition, @mentions could be leveraged to use the social network of each author to better predict Tweets that mention another user. A simple approach would be to extract a list of all tagged accounts for each user in the training data and create an indicator for each author's "network" for modeling. A more advanced approach might collect additional data to create 1- or 2-hop networks for each user. 

Other text encodings could also be considered in future development. N-grams could be used for phrases, TF-IDF might better identify words unique to each user, or Word2Vec could better take into account word meanings (despite their awful gendered King/Queen example...)

##### Modeling
A 80/20 split for training and validation data was used to estimate a model on the sampled corpus of Tweets. Validation accuracy averaged around 85% across multiple samples. The confusion matrix showed that the model predicts Obama the best. Important features and misclassified tweets were also explored (lots of Kim quotes and short tweets).

A "sureness" gif gauge was implemented in the tool using the probability estimates for each class. The gauge can be customized, but currently, a high probability (>95%) in the predicted class with low probabilities (<10%) in the other classes indicates a "very sure" prediction. Predictions with probability estimates lower than 70% are displayed with a "not sure". Future development would display data and more detailed model justifications for the user to consider.  

The Multinomial Naive Bayes model deployed was the baseline model. Future development would look at current research in authorship attribution and test additional models. A SVM or RNN might be successful, although in general I prefer to use simpler models with intuitive features. Given the differences in Obama's metadata, a multi-step decision-tree-ish modeling approach might also be worth testing.  