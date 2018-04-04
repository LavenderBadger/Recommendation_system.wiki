Recommendation systems
The Paradox of Choice: Too many options and not enough time.
Recommendation systems figure out what we'd like based on our preferences
Two main types
1. Collaborator
2. Content-based

Collaborator systems predict what you like based on what users like you have liked in the past

content based is based on what you liked

Netflix combines both

Steps: install dependencies. write scripts


pip install numpy as np
from light.fm.datasets import fetch_movielens
from lightfm import LightFM


#fetch data format it
data = fetch_movielens(min_rating =4.0)

#collects movies with a minimum rating of only 4 or greater

#print training and testing data

print(repr(data['train']))
print(repr(data['test']))

#create the model

model = lightFM(loss = 'warp')

#Warp is "weighted approximate-rank Pairwise"
#WARP uses gradient descent

#train the model

model.fit9data['train'], epochs = 30, num_threads = 2)

def sample_recommendation(model, data, user_ids):
	
	#number of users and movies in training data
	n_users, n_items = data['train'].shape

	#geenrate recommendations fore ach user_id
	#subarray within matrix

	for user_id in user_ids]

	known_positives = data['item_labels'] [data['train'].toscr()[user_id].indices

	#movies our model predicts they'll like
	scores = model.predict(user_id, np.arrange(n_items))

	#rank them in ascending
	top_items = data['item_labels'][np.argsort(-scores)]

	#print results
	print("User %s" % user_id)
	print("  known positives:")

	for x in known_positives[:3]:
		print("  %s" % x)

		print("   Recommended:")


		for x in top_items[:3]:
		print("  %s" % x)

template_recommendation(model, data,[3,25,450])