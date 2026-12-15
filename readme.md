EXP1  COLLECT CLEAN TRANSFORM HEALTHCARE DATA 

dataset link: https://www.kaggle.com/uciml/breast-cancer-wisconsin-data

#Importing the libraries and dataset
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
dataset = pd.read_csv('data.csv')
dataset.head()

#Data exploration
dataset.shape
dataset.info()
dataset.select_dtypes(include='object').columns
len(dataset.select_dtypes(include='object').columns)
dataset.select_dtypes(include=['float64','int64']).columns
len(dataset.select_dtypes(include=['float64','int64']).columns)
# statistical summary
dataset.describe()
dataset.columns

#Dealing with the missing values
dataset.isnull().values.any()
dataset.isnull().values.sum()
dataset.columns[dataset.isnull().any()]
len(dataset.columns[dataset.isnull().any()])
dataset['Unnamed: 32'].count()
dataset = dataset.drop(columns='Unnamed: 32')
dataset.shape
dataset.isnull().values.any()

#Dealing with categorical data
dataset.select_dtypes(include='object').columns
dataset['diagnosis'].unique()
dataset['diagnosis'].nunique()
dataset = pd.get_dummies(data=dataset, drop_first=True)
dataset.head()
(dataset.diagnosis_M == 0).sum() # B (0) values
(dataset.diagnosis_M == 1).sum() # M (1) values

#Correlation matrix and heatmap
dataset_2 = dataset.drop(columns='diagnosis_M')
dataset_2.head()
# Correlation matrix
corr = dataset.corr()
print(corr)

# heatmap
plt.figure(figsize=(20,10))
sns.heatmap(corr, annot=True)

fig, ax = plt.subplots(figsize=(100,100))
sns.boxplot(data=dataset, width= 0.5,ax=ax,  fliersize=3)

#Splitting the dataset train and test set
dataset.head()
# matrix of features / independent variables
x = dataset.iloc[:, 1:-1].values    #x = dataset.drop(['diagnosis_M'],axis=1)
x.shape
# target variable / dependent variable
y = dataset.iloc[:, -1].values   #y = dataset['diagnosis_M']
y.shape
from sklearn.model_selection import  train_test_split
x_train, x_test, y_train, y_test = train_test_split(x, y, test_size=0.2, random_state=0)
x_train.shape
x_test.shape
y_train.shape
y_test.shape

# Feature scaling
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
x_train = sc.fit_transform(x_train)
x_test = sc.transform(x_test)
x_train
x_test

#Part 2: Building the model
#1) Logistic regression
from sklearn.linear_model import LogisticRegression
classifir_lr = LogisticRegression(random_state=0)
classifir_lr.fit(x_train, y_train)
y_pred = classifir_lr.predict(x_test)
from sklearn.metrics import accuracy_score, confusion_matrix, f1_score, precision_score, recall_score
acc = accuracy_score(y_test, y_pred)
f1 = f1_score(y_test, y_pred)
prec = precision_score(y_test, y_pred)
rec = recall_score(y_test, y_pred)
results = pd.DataFrame([['Logistic Regression', acc, f1, prec, rec]],columns = ['Model', 'Accuracy', 'F1 Score', 'Precision', 'Recall'])
print(results)

cm = confusion_matrix(y_test, y_pred)
print(cm)

_____________________________________________________________________________________________________________________________________________________________


EXP2  AI for medical diagnosis based on MRI data.

!git clone https://github.com/hardik0/AI-for-Medicine-Specialization
%cd AI-for-Medicine-Specialization/AI-for-Medical-Diagnosis/

!pip install itk itkwidgets ipywidgets nibabel
# Import all the necessary packages
import numpy as np
import nibabel as nib
import itk
import itkwidgets
from ipywidgets import interact, interactive, IntSlider, ToggleButtons
import matplotlib.pyplot as plt
%matplotlib inline
import seaborn as sns
sns.set_style('darkgrid')

# Define the image path and load the data
image_path = "BraTS-Data/imagesTr/BRATS_001.nii.gz"
image_obj = nib.load(image_path)
print(f'Type of the image {type(image_obj)}')

# Extract data as numpy ndarray
image_data = image_obj.get_fdata()
type(image_data)

# Get the image shape and print it out
height, width, depth, channels = image_data.shape
print(f"The image object has the following dimensions: height: {height}, width:{width}, depth:{depth}, channels:{channels}")


# Select random layer number
maxval = 154
i = np.random.randint(0, maxval)
# Define a channel to look at
channel = 0
print(f"Plotting Layer {i} Channel {channel} of Image")
plt.imshow(image_data[:, :, i, channel], cmap='gray')
plt.axis('off');

# Define a function to visualize the data
def explore_3dimage(layer):
    plt.figure(figsize=(10, 5))
    channel = 2
    plt.imshow(image_data[:, :, layer, channel], cmap='gray');
    plt.title('Explore Layers of Brain MRI', fontsize=20)
    plt.axis('off')
    return layer
# Run the ipywidgets interact() function to explore the data
interact(explore_3dimage, layer=(0, image_data.shape[2] - 1));


# Define the data path and load the data
label_path = "./BraTS-Data/labelsTr/BRATS_001.nii.gz"
label_obj = nib.load(label_path)
type(label_obj)

# Extract data labels
label_array = label_obj.get_fdata()
type(label_array)

# Extract and print out the shape of the labels data
height, width, depth = label_array.shape
print(f"Dimensions of labels data array height: {height}, width: {width}, depth: {depth}")
print(f'With the unique values: {np.unique(label_array)}')
print("""Corresponding to the following label categories:
0: for normal
1: for edema
2: for non-enhancing tumor
3: for enhancing tumor""")

# Define a single layer for plotting
layer = 55
# Define a dictionary of class labels
classes_dict = {
    'Normal': 0.,
    'Edema': 1.,
    'Non-enhancing tumor': 2.,
    'Enhancing tumor': 3.
}
# Set up for plotting
fig, ax = plt.subplots(nrows=1, ncols=4, figsize=(50, 30))
for i in range(4):
    img_label_str = list(classes_dict.keys())[i]
    img = label_array[:,:,layer]
    mask = np.where(img == classes_dict[img_label_str], 255, 0)
    ax[i].imshow(mask)
    ax[i].set_title(f"Layer {layer} for {img_label_str}", fontsize=45)
    ax[i].axis('off')
plt.tight_layout()


# Create button values
select_class = ToggleButtons(
    options=['Normal','Edema', 'Non-enhancing tumor', 'Enhancing tumor'],
    description='Select Class:',
    disabled=False,
    button_style='info',
)
# Create layer slider
select_layer = IntSlider(min=0, max=154, description='Select Layer', continuous_update=False)
# Define a function for plotting images
def plot_image(seg_class, layer):
    print(f"Plotting {layer} Layer Label: {seg_class}")
    img_label = classes_dict[seg_class]
    mask = np.where(label_array[:,:,layer] == img_label, 255, 0)
    plt.figure(figsize=(10,5))
    plt.imshow(mask, cmap='gray')
    plt.axis('off');
# Use the interactive() tool to create the visualization
interactive(plot_image, seg_class=select_class, layer=select_layer)

_______________________________________________________________________________________________________________________________________________________________________


EXP3 LUNG XRAY PNEUMONIA 


# ==========================================
# 1. DOWNLOAD DATASET FROM KAGGLE
# ==========================================

%pip install -q kagglehub

import kagglehub
import os

path = kagglehub.dataset_download("pcbreviglieri/pneumonia-xray-images")
print("Dataset downloaded to:", path)


# Locate dataset folders
def find_folder(folder_name):
    for root, dirs, files in os.walk(path):
        if os.path.basename(root).lower() == folder_name.lower():
            return root
    raise FileNotFoundError(f"{folder_name} folder not found!")

train_path = find_folder("train")
test_path = find_folder("test")
valid_path = find_folder("val")

print("Train:", train_path)
print("Test:", test_path)
print("Validation:", valid_path)


# ==========================================
# 2. IMPORT LIBRARIES AND PARAMETERS
# ==========================================

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import seaborn as sns

batch_size = 16
img_height = 500
img_width = 500


# ==========================================
# 3. IMAGE PREPROCESSING
# ==========================================

from tensorflow.keras.preprocessing.image import ImageDataGenerator

image_gen = ImageDataGenerator(
    rescale=1./255,
    shear_range=0.2,
    zoom_range=0.2,
    horizontal_flip=True,
    rotation_range=15,
    width_shift_range=0.1,
    height_shift_range=0.1,
    brightness_range=(1.2, 1.5)
)

test_data_gen = ImageDataGenerator(rescale=1./255)


train = image_gen.flow_from_directory(
    train_path,
    target_size=(img_height, img_width),
    color_mode='grayscale',
    class_mode='binary',
    batch_size=batch_size
)

test = test_data_gen.flow_from_directory(
    test_path,
    target_size=(img_height, img_width),
    color_mode='grayscale',
    shuffle=False,
    class_mode='binary',
    batch_size=batch_size
)

valid = test_data_gen.flow_from_directory(
    valid_path,
    target_size=(img_height, img_width),
    color_mode='grayscale',
    class_mode='binary',
    batch_size=batch_size,
    shuffle=False
)

print("Class indices:", train.class_indices)


# ==========================================
# 4. DISPLAY SAMPLE TRAINING IMAGES
# ==========================================

plt.figure(figsize=(20, 12))

for i in range(10):
    X_batch, Y_batch = next(train)
    plt.subplot(2, 5, i + 1)
    dic = {0: 'NORMAL', 1: 'PNEUMONIA'}
    plt.title(dic[int(Y_batch[0])])
    plt.axis('off')
    plt.imshow(np.squeeze(X_batch[0]), cmap='gray')

plt.tight_layout()
plt.show()


# ==========================================
# 5. BUILD CNN MODEL
# ==========================================

from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, Conv2D, Flatten, MaxPooling2D

cnn = Sequential()

cnn.add(Conv2D(32, (3, 3), activation="relu",
               input_shape=(img_height, img_width, 1)))
cnn.add(MaxPooling2D(pool_size=(2, 2)))

cnn.add(Conv2D(32, (3, 3), activation="relu"))
cnn.add(MaxPooling2D(pool_size=(2, 2)))

cnn.add(Conv2D(32, (3, 3), activation="relu"))
cnn.add(MaxPooling2D(pool_size=(2, 2)))

cnn.add(Conv2D(64, (3, 3), activation="relu"))
cnn.add(MaxPooling2D(pool_size=(2, 2)))

cnn.add(Conv2D(64, (3, 3), activation="relu"))
cnn.add(MaxPooling2D(pool_size=(2, 2)))

cnn.add(Flatten())

cnn.add(Dense(128, activation="relu"))
cnn.add(Dense(64, activation="relu"))
cnn.add(Dense(1, activation="sigmoid"))

cnn.compile(
    optimizer='adam',
    loss='binary_crossentropy',
    metrics=['accuracy']
)

cnn.summary()


# ==========================================
# 6. MODEL ARCHITECTURE VISUALIZATION
# ==========================================

from tensorflow.keras.utils import plot_model

try:
    plot_model(
        cnn,
        show_shapes=True,
        show_layer_names=True,
        rankdir='TB',
        expand_nested=True
    )
except Exception as e:
    print("Model visualization skipped:", e)


# ==========================================
# 7. CALLBACKS
# ==========================================

from tensorflow.keras.callbacks import EarlyStopping, ReduceLROnPlateau

early = EarlyStopping(
    monitor="val_loss",
    mode="min",
    patience=3
)

learning_rate_reduction = ReduceLROnPlateau(
    monitor='val_loss',
    patience=2,
    verbose=1,
    factor=0.3,
    min_lr=0.000001
)

callbacks_list = [early, learning_rate_reduction]


# ==========================================
# 8. CLASS WEIGHTS
# ==========================================

from sklearn.utils.class_weight import compute_class_weight

weights = compute_class_weight(
    class_weight="balanced",
    classes=np.unique(train.classes),
    y=train.classes
)

cw = dict(zip(np.unique(train.classes), weights))

print(cw)


# ==========================================
# 9. TRAIN CNN MODEL
# ==========================================

train.reset()

history = cnn.fit(
    train,
    epochs=1,
    validation_data=valid,
    class_weight=cw,
    callbacks=callbacks_list
)


# Save model
cnn.save("cnn_pneu_vamp_model.keras")


# ==========================================
# 10. PLOT TRAINING HISTORY
# ==========================================

pd.DataFrame(history.history).plot(figsize=(10, 6))
plt.show()


# ==========================================
# 11. MODEL EVALUATION
# ==========================================

test.reset()

test_accu = cnn.evaluate(test)

print('The testing accuracy is:', test_accu[1] * 100, '%')


# ==========================================
# 12. PREDICTIONS AND CONFUSION MATRIX
# ==========================================

test.reset()

preds = cnn.predict(test, verbose=1)

predictions = (preds > 0.5).astype(int).ravel()

from sklearn.metrics import classification_report, confusion_matrix

cm = pd.DataFrame(
    confusion_matrix(test.classes, predictions, labels=[0, 1]),
    index=["Actual Normal", "Actual Pneumonia"],
    columns=["Predicted Normal", "Predicted Pneumonia"]
)

sns.heatmap(cm, annot=True, fmt="d")
plt.show()

print(classification_report(
    test.classes,
    predictions,
    target_names=['NORMAL', 'PNEUMONIA']
))


# ==========================================
# 13. DISPLAY TEST IMAGES WITH PREDICTIONS
# ==========================================

test.reset()

batches = [test[i] for i in range(len(test))]

x = np.concatenate([batch[0] for batch in batches])
y = np.concatenate([batch[1] for batch in batches])

print(x.shape)
print(y.shape)

dic = {0: 'NORMAL', 1: 'PNEUMONIA'}

start = 228 if len(x) >= 237 else 0
end = min(start + 9, len(x))

plt.figure(figsize=(20, 20))

for i in range(start, end):
    plt.subplot(3, 3, i - start + 1)
    if preds[i, 0] >= 0.5:
        out = '{:.2%} probability of Pneumonia'.format(preds[i, 0])
    else:
        out = '{:.2%} probability of Normal'.format(1 - preds[i, 0])
    plt.title(out + "\nActual case: " + dic[int(y[i])])
    plt.imshow(np.squeeze(x[i]), cmap='gray')
    plt.axis('off')

plt.tight_layout()
plt.show()


# ==========================================
# 14. PLOT ACTUAL AND PREDICTED VALUES
# ==========================================

import plotly.graph_objects as go

fig = go.Figure(go.Scatter(y=y))
fig.show()

fig = go.Figure(go.Scatter(y=predictions))
fig.show()


# ==========================================
# 15. PREDICTION ON YOUR OWN X-RAY IMAGE
# ==========================================

from tensorflow.keras.preprocessing import image

# Change this to your actual image location
hardik_path = r'C:\Users\Acer\Downloads\IM-0001-0001.jpeg'

hardik_img = image.load_img(
    hardik_path,
    target_size=(img_height, img_width),
    color_mode='grayscale'
)

# Preprocess image
pp_hardik_img = image.img_to_array(hardik_img)
pp_hardik_img = pp_hardik_img / 255.0
pp_hardik_img = np.expand_dims(pp_hardik_img, axis=0)

# Predict
hardik_preds = cnn.predict(pp_hardik_img)

probability = float(hardik_preds[0][0])

# Display result
plt.figure(figsize=(6, 6))
plt.axis('off')

if probability >= 0.5:
    out = '{:.2%} probability of Pneumonia'.format(probability)
else:
    out = '{:.2%} probability of Normal'.format(1 - probability)

plt.title("Chest X-Ray\n" + out)
plt.imshow(np.squeeze(pp_hardik_img), cmap='gray')
plt.show()
___________________________________________________________________________________________________________________________________________________________

EXP4 HEART ATTACK RISK

import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
%matplotlib inline


#from google.colab import drive
#drive.mount('/content/drive/')

#from path
df=pd.read_csv("heart.csv")

df= df.drop(['oldpeak','slp','thall'],axis=1)

df.head()

df.shape

df.isnull().sum()

df.corr()

sns.heatmap(df.corr())

plt.figure(figsize=(20, 10))
plt.title("Age of Patients")
plt.xlabel("Age")
sns.countplot(x='age',data=df)

plt.figure(figsize=(20, 10))
plt.title("*** of Patients,0=Female and 1=Male")
sns.countplot(x='***',data=df)

cp_data = df['cp'].value_counts().reset_index()

cp_data['cp'] = cp_data['cp'].map({
    0: 'Typical Angina',
    1: 'Atypical Angina',
    2: 'Non-anginal',
    3: 'Asymptomatic'
})
cp_data

plt.figure(figsize=(20, 10))
plt.title("Chest Pain of Patients")
sns.barplot(x=cp_data['cp'], y=cp_data['count'])
plt.show()

ecg_data = df['restecg'].value_counts().reset_index()
ecg_data['restecg'] = ecg_data['restecg'].map({
    0: 'normal',
    1: 'having ST-T wave abnormality',
    2: 'showing probable or definite left ventricular hypertrophy by Estes'
})
ecg_data

plt.figure(figsize=(20, 10))
plt.title("ECG data of Patients")
sns.barplot(x=ecg_data['restecg'],y= ecg_data['count'])


plt.figure(figsize=(20, 10))
plt.subplot(1, 2, 1)
sns.histplot(df['trtbps'], kde=True, color='magenta')
plt.xlabel("Resting Blood Pressure (mmHg)")
plt.subplot(1, 2, 2)
sns.histplot(df['thalachh'], kde=True, color='teal')
plt.xlabel("Maximum Heart Rate Achieved (bpm)")


plt.figure(figsize=(10, 10))
sns.histplot(df['chol'], kde=True, color='red')
plt.xlabel("Cholesterol")
plt.show()

df.head()

from sklearn.preprocessing import StandardScaler
scale=StandardScaler()
df= scale.fit_transform(df)
df=pd.DataFrame(df,columns=['age', '***', 'cp', 'trtbps', 'chol', 'fbs', 'restecg', 'thalachh','exng', 'caa', 'output'])


X= df.iloc[:,:-1]
X

y= df.iloc[:,-1:]
y

from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=101)
print(y)

#logistic regression
from sklearn.linear_model import LogisticRegression
from sklearn.preprocessing import LabelEncoder
lbl= LabelEncoder()
encoded_y= lbl.fit_transform(y_train)
logreg= LogisticRegression()
logreg = LogisticRegression()
logreg.fit(X_train, encoded_y)

Y_pred1 = logreg.predict(X_test)
Y_pred1

from sklearn.metrics import accuracy_score
from sklearn.metrics import confusion_matrix
encoded_ytest= lbl.fit_transform(y_test)
Y_pred1 = logreg.predict(X_test)
lr_conf_matrix = confusion_matrix(encoded_ytest,Y_pred1 )
lr_acc_score = accuracy_score(encoded_ytest, Y_pred1)

lr_conf_matrix

print(lr_acc_score*100,"%")

#decision tree
from sklearn.tree import DecisionTreeClassifier
tree= DecisionTreeClassifier()
tree.fit(X_train,encoded_y)

ypred2=tree.predict(X_test)
encoded_ytest= lbl.fit_transform(y_test)
tree_conf_matrix = confusion_matrix(encoded_ytest,ypred2 )
tree_acc_score = accuracy_score(encoded_ytest, ypred2)

tree_conf_matrix

print(tree_acc_score*100,"%")

#Random forest
from sklearn.ensemble import RandomForestClassifier
rf= RandomForestClassifier()
rf.fit(X_train,encoded_y)
ypred3 = rf.predict(X_test)
rf_conf_matrix = confusion_matrix(encoded_ytest,ypred3 )
rf_acc_score = accuracy_score(encoded_ytest, ypred3)
print(rf_conf_matrix)
print(rf_acc_score*100,"%")


#k nearest neighbours
from sklearn.neighbors import KNeighborsClassifier
error_rate= []
for i in range(1,40):
    knn= KNeighborsClassifier(n_neighbors=i)
    knn.fit(X_train,encoded_y)
    pred= knn.predict(X_test)
    error_rate.append(np.mean(pred != encoded_ytest))

plt.figure(figsize=(10,6))
plt.plot(range(1,40),error_rate,color='blue', linestyle='dashed', marker='o',
         markerfacecolor='red', markersize=10)
plt.xlabel('K Vlaue')
plt.ylabel('Error rate')
plt.title('To check the correct value of k')
plt.show()

knn= KNeighborsClassifier(n_neighbors=12)
knn.fit(X_train,encoded_y)
ypred4= knn.predict(X_test)

knn_conf_matrix = confusion_matrix(encoded_ytest,ypred4 )
knn_acc_score = accuracy_score(encoded_ytest, ypred4)

knn_conf_matrix

print(knn_acc_score*100,"%")

#SVM
from sklearn import svm
svm= svm.SVC()
svm.fit(X_train,encoded_y)
ypred5= svm.predict(X_test)
svm_conf_matrix = confusion_matrix(encoded_ytest,ypred5)
svm_acc_score = accuracy_score(encoded_ytest, ypred5)

svm_conf_matrix

print(svm_acc_score*100,"%")


#all model accuracy
model_acc= pd.DataFrame({'Model' : ['Logistic Regression','Decision Tree','Random Forest','K Nearest Neighbor','SVM'],'Accuracy' : [lr_acc_score*100,tree_acc_score*100,rf_acc_score*100,knn_acc_score*100,svm_acc_score*100]})
model_acc = model_acc.sort_values(by=['Accuracy'],ascending=False)
model_acc
_____________________________________________________________________________________________________________________________________________________________

EXP****TRACT MEDICAL INFO FROM CLICNICAL TEXT

1ST CHECK PYTHON VERSION
!python --version
IF Python 3.12 THEN RUN CODE 
IF 3.13 THEN GO TO ANACONDA PROMPT IN PC
TYPE:
python -m ipykernel install --user --name scispacy_env --display-name "Python 3.12 (scispacy_env)"

AND IN JUYPTER CHANGE KERNEL TO scispacy_env and restart kernel
IF STILL NOT THEN LAUNCH JUYPTER FROM ANACONDA NAVIGATOR



!pip install -U scispacy==0.6.2

# Install the matching models directly from the official scispaCy release URLs to ensure integrity
!pip install https://s3-us-west-2.amazonaws.com/ai2-s2-scispacy/releases/v0.5.4/en_core_sci_sm-0.5.4.tar.gz
!pip install https://s3-us-west-2.amazonaws.com/ai2-s2-scispacy/releases/v0.5.4/en_core_sci_md-0.5.4.tar.gz
!pip install https://s3-us-west-2.amazonaws.com/ai2-s2-scispacy/releases/v0.5.4/en_ner_bc5cdr_md-0.5.4.tar.gz

pip install render

import scispacy
import spacy
#Core models
import en_core_sci_sm
import en_core_sci_md
#NER specific models
import en_ner_bc5cdr_md # extracting disease and drugs
#Tools for extracting & displaying data
from spacy import displacy
import pandas as pd

mtsample_df=pd.read_csv('mtsamples.csv')
mtsample_df.head()

# Pick specific transcription to use (row 3, column "transcription") and test the scispacy NER model
text = mtsample_df.loc[10, "transcription"]

nlp_sm = spacy.load("en_core_sci_sm")
doc = nlp_sm(text)
#Display resulting
#entity extraction
displacy_image = displacy.render(doc, jupyter=True,style='ent')

nlp_md = en_core_sci_md.load()
doc = nlp_md(text)
#Display resulting entity extraction
displacy_image = displacy.render(doc, jupyter=True,style='ent')

nlp_bcc = en_ner_bc5cdr_md.load()
doc = nlp_bcc(text)
#Display resulting entity extraction
displacy_image = displacy.render(doc, jupyter=True,style='ent')

doc = nlp_bcc(text)
print(doc.ents)
print("TEXT", "START", "END", "ENTITY TYPE")
for ent in doc.ents:
    print(ent.text, ent.start_char, ent.end_char, ent.label_)

mtsample_df.dropna(subset=['transcription'], inplace=True)
mtsample_df_subset = mtsample_df.sample(n=100, replace=False, random_state=42)   #replacebool, default False :disallow sampling of the same row more than once.
mtsample_df_subset.info()
mtsample_df_subset.head()

from spacy.matcher import Matcher
pattern = [{'ENT_TYPE':'CHEMICAL'}, {'LIKE_NUM': True}, {'IS_ASCII': True}]
matcher = Matcher(nlp_bcc.vocab)
matcher.add("DRUG_DOSE", [pattern])

for transcription in mtsample_df_subset['transcription']:
    doc = nlp_bcc(transcription)
    matches = matcher(doc)
    for match_id, start, end in matches:
        string_id = nlp_bcc.vocab.strings[match_id]  # get string representation
        span = doc[start:end]  # the matched span adding drugs doses
        print(span.text, start, end, string_id,)




_______________________________________________________________________________________________________________________________________________________________

EXP6 PARKINSON

import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
from sklearn import metrics

from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, confusion_matrix

# Load the dataset
df = pd.read_csv("parkinsons.data")

# Dataset information
print("Dataset Loaded Successfully!")
print("\nFirst few rows of the dataset:")
print(df.head())
print("\nDataset Shape:", df.shape)
print("\nDataset Information:")
print(df.info())

df.shape

df.describe()

df.columns

plt.figure(figsize=(10, 6))
df.status.hist()
plt.xlabel('status')
plt.ylabel('Frequencies')
plt.plot()

plt.figure(figsize=(10, 6))
sns.barplot(x='status', y='NHR', data=df)

plt.figure(figsize=(10, 6))
sns.barplot(x='status', y='NHR', data=df)

plt.figure(figsize=(10, 6))
sns.barplot(x='status', y='RPDE', data=df)

rows = 3
cols = 7
fig, ax = plt.subplots(nrows=rows, ncols=cols, figsize=(16, 4))
col = df.columns
index = 1
for i in range(rows):
    for j in range(cols):
        sns.histplot(df[col[index]], ax=ax[i][j])
        index = index + 1
plt.tight_layout()

df.drop(['name'], axis=1, inplace=True)

X = df.drop(labels=['status'], axis=1)
Y = df['status']
X.head()

Y.head()

X_train, X_test, Y_train, Y_test = train_test_split(X, Y, test_size=0.2, random_state=40)
print(X_train.shape, X_test.shape, Y_train.shape, Y_test.shape)

log_reg = LogisticRegression().fit(X_train, Y_train)
# predict on train
train_preds = log_reg.predict(X_train)
# accuracy on train
print("Model accuracy on train is: ", accuracy_score(Y_train, train_preds))
# predict on test
test_preds = log_reg.predict(X_test)
# accuracy on test
print("Model accuracy on test is: ", accuracy_score(Y_test, test_preds))
print('-'*50)
# Confusion matrix
print("confusion_matrix train is: ", confusion_matrix(Y_train, train_preds))
print("confusion_matrix test is: ", confusion_matrix(Y_test, test_preds))


RF = RandomForestClassifier().fit(X_train, Y_train)
# predict on train
train_preds2 = RF.predict(X_train)
# accuracy on train
print("Model accuracy on train is: ", accuracy_score(Y_train, train_preds2))
# predict on test
test_preds2 = RF.predict(X_test)
# accuracy on test
print("Model accuracy on test is: ", accuracy_score(Y_test, test_preds2))
print('-'*50)
# Confusion matrix
print("confusion_matrix train is: ", confusion_matrix(Y_train, train_preds2))
print("confusion_matrix test is: ", confusion_matrix(Y_test, test_preds2))

print((Y_test != test_preds2).sum(), '/', ((Y_test == test_preds2).sum() + (Y_test != test_preds2).sum()))

print('KappaScore is: ', metrics.cohen_kappa_score(Y_test, test_preds2))

test_preds2

test_preds2, Y_test

ddf=pd.DataFrame(data=[test_preds2,Y_test])

from sklearn.naive_bayes import GaussianNB
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import RandomForestClassifier
from sklearn.neighbors import KNeighborsClassifier
from sklearn.svm import SVC
from sklearn.metrics import accuracy_score, confusion_matrix, recall_score, cohen_kappa_score
from sklearn.model_selection import train_test_split

X_train, X_test, Y_train, Y_test = train_test_split(X, Y, test_size=0.2, random_state=40)

DT = DecisionTreeClassifier().fit(X_train, Y_train)
# Predict on train data
train_preds3 = DT.predict(X_train)
print("Model accuracy on train is:", accuracy_score(Y_train, train_preds3))
# Predict on test data
test_preds3 = DT.predict(X_test)
print("Model accuracy on test is:", accuracy_score(Y_test, test_preds3))

print("Confusion matrix train:", confusion_matrix(Y_train, train_preds3))
print("Confusion matrix test:", confusion_matrix(Y_test, test_preds3))
# Wrong predictions
print("Wrong predictions:", (Y_test != test_preds3).sum(), '/', ((Y_test == test_preds3).sum() + (Y_test != test_preds3).sum()))
# Kappa Score
print("Kappa Score:", cohen_kappa_score(Y_test, test_preds3))


NB = GaussianNB().fit(X_train, Y_train)
# Predict on train data
train_preds4 = NB.predict(X_train)
print("Model accuracy on train is:", accuracy_score(Y_train, train_preds4))
# Predict on test data
test_preds4 = NB.predict(X_test)
print("Model accuracy on test is:", accuracy_score(Y_test, test_preds4))
print("Confusion matrix train:", confusion_matrix(Y_train, train_preds4))
print("Confusion matrix test:", confusion_matrix(Y_test, test_preds4))
# Wrong predictions
print("Wrong predictions:", (Y_test != test_preds4).sum(), '/', ((Y_test == test_preds4).sum() + (Y_test != test_preds4).sum()))
# Kappa Score
print("Kappa Score:", cohen_kappa_score(Y_test, test_preds4))


KNN = KNeighborsClassifier().fit(X_train, Y_train)
# Predict on train data
train_preds5 = KNN.predict(X_train)
print("Model accuracy on train is:", accuracy_score(Y_train, train_preds5))
# Predict on test data
test_preds5 = KNN.predict(X_test)
print("Model accuracy on test is:", accuracy_score(Y_test, test_preds5))
print("Confusion matrix train:", confusion_matrix(Y_train, train_preds5))
print("Confusion matrix test:", confusion_matrix(Y_test, test_preds5))
# Wrong predictions
print("Wrong predictions:", (Y_test != test_preds5).sum(), '/', ((Y_test == test_preds5).sum() + (Y_test != test_preds5).sum()))
# Kappa Score
print("Kappa Score:", cohen_kappa_score(Y_test, test_preds5))

SVM = SVC(kernel='linear').fit(X_train, Y_train)
# Predict on train data
train_preds6 = SVM.predict(X_train)
print("Model accuracy on train is:", accuracy_score(Y_train, train_preds6))
# Predict on test data
test_preds6 = SVM.predict(X_test)
print("Model accuracy on test is:", accuracy_score(Y_test, test_preds6))
print("Confusion matrix train:", confusion_matrix(Y_train, train_preds6))
print("Confusion matrix test:", confusion_matrix(Y_test, test_preds6))
# Recall Score
print("Recall score:", recall_score(Y_test, test_preds6))
# Wrong predictions
print("Wrong predictions:", (Y_test != test_preds6).sum(), '/', ((Y_test == test_preds6).sum() + (Y_test != test_preds6).sum()))
# Kappa Score
print("Kappa Score:", cohen_kappa_score(Y_test, test_preds6))


__________________________________________________________________________________________________________________________________________________________________

EXP7 SENTIMENT ANALYSIS AMAZON REVIEWS

import pandas as pd
import seaborn as sns
from wordcloud import WordCloud
import matplotlib.pyplot as plt
import nltk
from nltk.stem import WordNetLemmatizer
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize
from sklearn.model_selection import train_test_split
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics import confusion_matrix, classification_report
from sklearn.linear_model import LogisticRegression
import pandas as pd
import numpy as np
import warnings
warnings.filterwarnings('ignore')
import re
import string
import pickle

!git clone https://gitlab.com/sayantan.world98/sentiment-analysis-amazon-health-and-personal-care.git

df = pd.read_json('sentiment-analysis-amazon-health-and-personal-care/dataset/Health_and_Personal_Care_5.json', lines=True)

df.head()

df['overall'].value_counts()

positives = df['overall'][(df.overall == 5) | (df.overall == 4)]
negatives = df['overall'][(df.overall == 2) | (df.overall == 1)]
print('Total length of the data is:         {}'.format(df.shape[0]))
print('No. of positve tagged sentences is:  {}'.format(len(positives)))
print('No. of negative tagged sentences is: {}'.format(len(negatives)))
df_pos = df[df['overall'].isin([4, 5])]
df_neg = df[df['overall'].isin([1, 2])]

df['score'] = df.helpful.apply(lambda x: x[0] / (x[1] + 2))

df_all = pd.concat([df_pos, df_neg])

#Perform Binary Classification
def sentiment_score(n):
  if n == 5 or n == 4:
    return 1
  return 0
df_all['overall']=df_all['overall'].apply(lambda x: sentiment_score(x))

df_all['overall'].value_counts()

df_all.head()

df_all = df_all.drop(['reviewerName', 'helpful', 'unixReviewTime', 'reviewTime', 'summary', 'asin', 'reviewerID'], axis=1)

df_all.head()

df_all.reset_index().drop(['index'], axis=1)

#Data Visualization
def word_count(words):
    return len(words.split())

df_all['word count'] = df_all['reviewText'].apply(word_count)

p = df_all['word count'][df_all.overall == 1]
n = df_all['word count'][df_all.overall == 0]
plt.figure(figsize=(12,6))
plt.xlim(0,400)
plt.xlabel('Word count')
plt.ylabel('Frequency')
g = plt.hist([p, n], color=['g','r'], alpha=0.5, label=['positive','negative'], bins=50)
plt.legend(loc='upper right')

df_all = df_all.drop(['word count'], axis=1)

#Data Processing
nltk.download(["punkt", "punkt_tab", "wordnet", "stopwords"], quiet=True)
stop_words = set(stopwords.words("english"))
lemmatizer = WordNetLemmatizer()
def process_review(review):
    review = str(review).lower().translate(str.maketrans("", "", string.punctuation))
    words = word_tokenize(review)
    return " ".join(
        lemmatizer.lemmatize(word)
        for word in words
        if word not in stop_words and len(word) > 1
    )
df["processed_reviews"] = df["reviewText"].apply(process_review)
df[["reviewText", "processed_reviews", "overall"]].head()

#Vectorization and Splitting the data
X = df_all['processed_reviews'].values
y = df_all['overall'].values

print(X.shape)
print(y.shape)

#Convert text to word frequency vectors
vector = TfidfVectorizer(sublinear_tf=True)
X = vector.fit_transform(X)
print(f'Vector fitted.')

print(X.shape)
print(y.shape)

#Split train and test
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.20, random_state=42)

#Evaluating the Model
def model_Evaluate(model):
    acc_train=model.score(X_train, y_train)
    acc_test=model.score(X_test, y_test)

    print('Accuracy of model on training data : {}'.format(acc_train*100))
    print('Accuracy of model on testing data : {} \n'.format(acc_test*100))

    y_pred = model.predict(X_test)

    print(classification_report(y_test, y_pred))

    cf_matrix = confusion_matrix(y_test, y_pred)

    print(cf_matrix)
    categories  = ['Negative','Positive']
    group_names = ['True Neg','False Pos', 'False Neg','True Pos']
    group_percentages = ['{0:.2%}'.format(value) for value in cf_matrix.flatten() / np.sum(cf_matrix)]

    labels = [f'{v1}\n{v2}' for v1, v2 in zip(group_names,group_percentages)]
    labels = np.asarray(labels).reshape(2,2)

    sns.heatmap(cf_matrix, annot = labels, cmap = 'YlGn',fmt = '',
                xticklabels = categories, yticklabels = categories)

    plt.xlabel("Predicted values", fontdict = {'size':14}, labelpad = 10)
    plt.ylabel("Actual values"   , fontdict = {'size':14}, labelpad = 10)
    plt.title ("Confusion Matrix", fontdict = {'size':18}, pad = 20)

#Logistic Regression
lg = LogisticRegression()
lg.fit(X_train, y_train)
model_Evaluate(lg)

#Model Saving, Loading and Prediction
import pickle
file = open('vectoriser.pickle','wb')
pickle.dump(vector, file)
file.close()
file = open('logisticRegression.pickle','wb')
pickle.dump(lg, file)
file.close()

#Predict using saved model
with open("vectoriser.pickle", "wb") as f:
    pickle.dump(vector, f)
with open("logisticRegression.pickle", "wb") as f:
    pickle.dump(lg, f)


with open("vectoriser.pickle", "rb") as f:
    vectoriser = pickle.load(f)
with open("logisticRegression.pickle", "rb") as f:
    loaded_model = pickle.load(f)
def predict_reviews(texts):
    processed = [process_review(text) for text in texts]
    predictions = loaded_model.predict(vectoriser.transform(processed))
    return pd.DataFrame({
        "text": texts,
        "sentiment": ["Positive" if p == 1 else "Negative" for p in predictions]
    })
sample_reviews = [
    "Such an amazing trimmer. It is a must buy. Completely satisfied with the purchase.",
    "Absolute garbage. Do not buy this, I would give this zero star if possible.",
    "Definitely worth it if you can sell one of your kidney to afford it."
]
predict_reviews(sample_review**********************************************************************************************************************************************************************P8 DIABETES

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from matplotlib import pyplot as plt
%matplotlib inline
df = pd.read_csv("diabetes.csv")

df.head()

df.info()

df.isnull().sum()

df.describe()

# CHecking 0 value rows in specific columns

x = df[["Glucose","BloodPressure","SkinThickness","Insulin","BMI"]] == 0
x = x.sum()
print(x)

# change 0 values to NAN for fewer missing rows
# Mark as Nan
df[["BloodPressure","Glucose","BMI"]] = df[["BloodPressure","Glucose","BMI"]].replace(0, np.nan)
# fill missing values with mean column values
df.fillna(df.mean(), inplace=True)

df.describe()

# Mark as Nan
df[["SkinThickness","Insulin"]] = df[["SkinThickness","Insulin"]].replace(0, np.nan)
fig = df.hist(figsize = (20,15))

# Creating a dataframe df1 with Median values of Skin thickness and median values of Insulin
df1 = df.copy()
df1['SkinThickness'].fillna(df1['SkinThickness'].median(), inplace=True)
df1['Insulin'].fillna(df1['Insulin'].median(), inplace=True)

# Creating a dataframe df2 with Median values for Skin Thickness but removing the missing data for Insulin
df2 = df.copy()
df2['SkinThickness'].fillna(df2['SkinThickness'].median(), inplace=True)
df2.dropna(inplace=True)

# Checking for Null Values in df1
df1.info()

# Checking for Null Values in df2
df2.info()

fig = df1.hist(figsize = (20,15))

# Data Ranges
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
plt.figure()
df1.plot(kind='box', subplots=True, layout=(3,3), sharex=False, sharey=False, figsize=(15,15))
plt.show()

# Age Analysis
fig = sns.FacetGrid(df1, hue="Outcome", aspect =5)
fig.map(sns.kdeplot, 'Age', shade=True)
oldest = df1['Age'].max()
fig.set(xlim=(0, oldest))
fig.add_legend()

# Inslin

fig = sns.FacetGrid(df2, hue="Outcome", aspect=4)
fig.map(sns.kdeplot, 'Insulin', shade=True)
oldest = df2['Insulin'].max()
fig.set(xlim=(0, oldest))
fig.add_legend()

# BMI

fig = sns.FacetGrid(df1, hue="Outcome", aspect=4)
fig.map(sns.kdeplot, 'BMI', shade=True)
oldest = df1['BMI'].max()
fig.set(xlim=(0, oldest))
fig.add_legend()

# Blood Pressure

fig = sns.FacetGrid(df1, hue="Outcome", aspect=4)
fig.map(sns.kdeplot, 'BloodPressure', shade=True)
oldest = df1['BloodPressure'].max()
fig.set(xlim=(0, oldest))
fig.add_legend()

# Glucose

fig = sns.FacetGrid(df1, hue="Outcome", aspect=4)
fig.map(sns.kdeplot, 'Glucose', shade=True)
oldest = df1['Glucose'].max()
fig.set(xlim=(0, oldest))
fig.add_legend()

# Diabetes Pedigree Function

fig = sns.FacetGrid(df1, hue="Outcome", aspect=4)
fig.map(sns.kdeplot, 'DiabetesPedigreeFunction', shade=True)
oldest = df1['DiabetesPedigreeFunction'].max()
fig.set(xlim=(0, oldest))
fig.add_legend()

# Pregnancies

fig = sns.FacetGrid(df1, hue="Outcome", aspect=4)
fig.map(sns.kdeplot, 'Pregnancies', shade=True)
oldest = df1['Pregnancies'].max()
fig.set(xlim=(0, oldest))
fig.add_legend()

# SkinThickness

fig = sns.FacetGrid(df2, hue="Outcome", aspect=4)
fig.map(sns.kdeplot, 'SkinThickness', shade=True)
oldest = df2['SkinThickness'].max()
fig.set(xlim=(0, oldest))
fig.add_legend()

# For dataframe 1 with assumed missing values:

plt.figure(figsize=(16, 16))
sns.heatmap(df1.corr(), annot=True, cmap="RdYlGn", annot_kws={"size":15})

# For dataframe 2 without Insulin missing values:

plt.figure(figsize=(16, 16))
sns.heatmap(df2.corr(), annot=True, cmap="RdYlGn", annot_kws={"size":15})

from sklearn.model_selection import train_test_split
train,test= train_test_split(df1,test_size=0.25,random_state=0,stratify=df1['Outcome'])# stratify the outcome
train_X=train[train.columns[:8]]
test_X=test[test.columns[:8]]
train_Y=train['Outcome']
test_Y=test['Outcome']

#logistic regression
from sklearn.linear_model import LogisticRegression
from sklearn import metrics
import warnings
warnings.filterwarnings('ignore')
m = LogisticRegression()
m.fit(train_X,train_Y)
p = m.predict(test_X)

# Results
print('The accuracy Score is:\n',metrics.accuracy_score(p,test_Y))

# Original data split
from sklearn.model_selection import train_test_split
train,test= train_test_split(df1,test_size=0.25,random_state=0,stratify=df1['Outcome'])# stratify the outcome
train_X=train[train.columns[:8]]
test_X=test[test.columns[:8]]
train_Y=train['Outcome']
test_Y=test['Outcome']



# Random Forest Model
from sklearn.ensemble import RandomForestClassifier
model= RandomForestClassifier(n_estimators=100,random_state=0)
model.fit(train_X,train_Y)
p = model.predict(test_X)
# Results
print('The accuracy Score is:\n',metrics.accuracy_score(p,test_Y))


The accuracy for both Logistic regression and Random Forest have been the same as 77%. We will try to imporve the model using a feature selection technique.

Backward Selection Technique
Step 1:
We will evaluate the Important features and remove the one with least importance and check our accuracy changes.
pd.Series(model.feature_importances_,index= train_X.columns).sort_values(ascending=False)


# RF on df1 without "SkinThickness"

# Train Test Split
train,test= train_test_split(df1[['Glucose','BMI','Age', 'DiabetesPedigreeFunction', 'Insulin', 'BloodPressure','Pregnancies','Outcome']],test_size=0.25,random_state=0,stratify=df1['Outcome'])# stratify the outcome
train_X=train[train.columns[:7]]
test_X=test[test.columns[:7]]
train_Y=train['Outcome']
test_Y=test['Outcome']
# Random Forest Model
model1= RandomForestClassifier(n_estimators=100,random_state=0)
model1.fit(train_X,train_Y)
p1 = model1.predict(test_X)
# Accuracy Results
print('The accuracy Score is:\n',metrics.accuracy_score(p1,test_Y))


Step 2:
We can see that the model accuracy has improved when we remove "Skin Thickness" parameter. 
Now, we would remove the next least important parameter and check the model accuracy

# RF on df1 without "SkinThickness" and "Pregnancies"
# Train Test Split
train,test= train_test_split(df1[['Glucose','BMI','Age', 'DiabetesPedigreeFunction', 'Insulin', 'BloodPressure','Outcome']],test_size=0.25,random_state=0,stratify=df1['Outcome'])# stratify the outcome
train_X=train[train.columns[:6]]
test_X=test[test.columns[:6]]
train_Y=train['Outcome']
test_Y=test['Outcome']
# Random Forest Model
model2= RandomForestClassifier(n_estimators=100,random_state=0)
model2.fit(train_X,train_Y)
p2 = model2.predict(test_X)
# Accuracy Results
print('The accuracy Score is:\n',metrics.accuracy_score(p2,test_Y))


Step 3: Stop
Since we realise that after removing pregnanices as a parameter, our model accuracy drops back to 77%. That means the parameter is still important for an accuracy measurement. If we are interested in a less complex model we could chose to remove this parameter but for now, we will use the model without "SkinThickness" which gives us the highest accuracy.

# Accuracy Results
print('The accuracy Score is:\n',metrics.accuracy_score(p1,test_Y))
print('\n \n The confusion matrix: \n', metrics.confusion_matrix(p1, test_Y))
print('\n\n The metrics classification report:\n ', metrics.classification_report(p1, test_Y))

# Calculating AUC
# Using possitive porbability for AUC
prob=p1
#AUC
auc = metrics.roc_auc_score(test_Y, prob)
print('AUC: %.2f' % auc)


# Define ROC Curve
def plot_roc_curve(fpr, tpr):
    plt.plot(fpr, tpr, color='yellow', label='ROC')
    plt.plot([0, 1], [0, 1], color='darkblue', linestyle='--')
    plt.xlabel('False Positive Rate')
    plt.ylabel('True Positive Rate')
    plt.title('Receiver Operating Characteristic (ROC) Curve')
    plt.legend()
    plt.show()
fpr, tpr, thresholds = metrics.roc_curve(test_Y, prob)
plot_roc_curve(fpr, tpr)
