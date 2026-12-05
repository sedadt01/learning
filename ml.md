# Three types of Machine Learning
## 1) *Reinforcement Learning*
#### ► Used for deciding sequential actions , like a robot deciding its path or its next move in a chess game
❖ not as common as the others

❖ uses complex mathematics, like game theory
## 2) *Supervised Learning*
#### ► Training data is "labeled"
## 3) *Unsupervised Learning*
#### ► Training data only has features
##### ► Useful for:
&emsp; ◼︎ Anomaly detection

&emsp; ◼︎ Clustering, e.g., *dividing data into groups* based on similarity
#### ● In reality, data doesn't always come with labels
##### &emsp; ◯ Requires manual labor to label
##### &emsp; ◯ Labels are unknown
#### ● No labels: model is unsupervised and finds its own patterns
# Training Data

● **Training data**: existing data to learn from

● **Training a model**: when a model is being built from training data

&emsp; ◯ can take from nanoseconds to weeks

# Machine Learning Workflow

<img width="978" height="515" alt="Screenshot 2026-12-05 at 19 15 32" src="https://github.com/user-attachments/assets/06604d31-75e1-455e-a053-efa2898b7c4b" />


### Step 1: *Extract Features*
#### &nbsp; ❖ Choosing features and manipulating the dataset
### Step 2: *Split Dataset*
#### &nbsp; ❖ Train and test dataset
#### &emsp; ▶︎ Test dataset: *unseen data* (-> 4)
#### &emsp; ▶︎ Train dataset (-> 3)
### Step 3: *Train model*
#### &nbsp; ❖ Input train dataset into a machine learning model
#### &emsp; ▶︎ To do this, the train dataset is inputted into a chosen ML model
### Step 4: *Evaluate*
#### &nbsp; ❖ *If desired performance isn't reached*: tune the model and repeat Step 3
#### &emsp; ● Many ways to evaluate:
##### &emsp;&emsp; ◯ What is the average error of the predictions?
##### &emsp;&emsp; ◯ What percentage of the model's predictions fell within a 10% margin of the true value?
#### Ask in the end: Is the performance good enough?
#### &emsp; ☐ YES: Our model is ready to use
#### &emsp; ☐ NO: Tune the model and re-train it(*Step 3*)
##### &emsp;&emsp; ◯ e.g., change the model's options, add/remove features
###### tuning the model can take a while and if performance isn't improving, often times it means you don't have enough training data

<img width="781" height="350" alt="Screenshot 2026-12-05 at 19 29 05" src="https://github.com/user-attachments/assets/0d82cc36-802b-4f89-8ba0-108d490613c2" />
