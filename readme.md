# EXPERIMENT 1 – SMART SECURITY SYSTEM

**Aim / Problem Statement:** A smart security system grants access only when both a valid ID card and biometric verification are available. Develop a model to determine whether access should be granted.

**Solution:**
```python
from sklearn.linear_model import Perceptron

X = [[0,0], [0,1], [1,0], [1,1]]
y = [0,0,0,1]

model = Perceptron(max_iter=1000, tol=None)
model.fit(X, y)

print("Output:", model.predict(X))
```

---

# EXPERIMENT 2 – WORKSHOP REGISTRATION

**Aim / Problem Statement:** A student can attend a workshop if registered either online or offline. Determine eligibility.

**Solution:**
```python
from sklearn.linear_model import Perceptron

X = [[0,0], [0,1], [1,0], [1,1]]
y = [0,1,1,1]

model = Perceptron(max_iter=1000, tol=None)
model.fit(X, y)

print("Output:", model.predict(X))
```

---

# EXPERIMENT 3 – SMART LIGHTING SYSTEM

**Aim / Problem Statement:** A light turns ON only when exactly one of two switches is ON. Simulate the system.

**Solution:**
```python
from sklearn.neural_network import MLPClassifier

X = [[0,0], [0,1], [1,0], [1,1]]
y = [0,1,1,0]

model = MLPClassifier(
    hidden_layer_sizes=(4,),
    activation='tanh',
    solver='lbfgs',
    max_iter=5000,
    random_state=42
)

model.fit(X, y)

print("Output:", model.predict(X))
```

---

# EXPERIMENT 4 – STUDENT PERFORMANCE

**Aim / Problem Statement:** Predict whether a student will pass based on study hours.

**Solution:**
```python
from sklearn.neural_network import MLPClassifier
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline

X = [[1], [2], [3], [4], [5], [6]]
y = [0,0,0,1,1,1]

model = make_pipeline(
    StandardScaler(),
    MLPClassifier(
        hidden_layer_sizes=(4,),
        solver='lbfgs',
        max_iter=5000,
        random_state=42
    )
)

model.fit(X, y)

print("Output:", model.predict(X))
```

---

# EXPERIMENT 5 – EXAMINATION ELIGIBILITY

**Aim / Problem Statement:** Predict examination eligibility using attendance percentage.

**Solution:**
```python
from sklearn.neural_network import MLPClassifier
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline

X = [[50], [60], [70], [75], [80], [90]]
y = [0,0,0,1,1,1]

model = make_pipeline(
    StandardScaler(),
    MLPClassifier(
        hidden_layer_sizes=(4,),
        solver='lbfgs',
        max_iter=5000,
        random_state=42
    )
)

model.fit(X, y)

print("Output:", model.predict(X))
```

---

# EXPERIMENT 6 – EMPLOYEE TRAINING

**Aim / Problem Statement:** Predict employee training eligibility using performance score.

**Solution:**
```python
from sklearn.linear_model import SGDClassifier
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline

X = [[10], [20], [30], [40], [50], [60]]
y = [0,0,0,1,1,1]

model = make_pipeline(
    StandardScaler(),
    SGDClassifier(
        loss='perceptron',
        max_iter=5000,
        tol=None,
        random_state=42
    )
)

model.fit(X, y)

print("Output:", model.predict(X))
```

---

# EXPERIMENT 7 – RECRUITMENT SCREENING

**Aim / Problem Statement:** Predict candidate shortlisting using aptitude score.

**Solution:**
```python
from sklearn.linear_model import SGDClassifier
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline

X = [[30], [40], [50], [60], [70], [80]]
y = [0,0,0,1,1,1]

model = make_pipeline(
    StandardScaler(),
    SGDClassifier(
        loss='perceptron',
        max_iter=5000,
        tol=None,
        random_state=42
    )
)

model.fit(X, y)

print("Output:", model.predict(X))
```

---

# EXPERIMENT 8 – IMAGE FEATURE EXTRACTION

**Aim / Problem Statement:** Apply a 3x3 filter on the given image matrix and display the convolution result.

**Solution:**
```python
image = [
    [1,2,3],
    [4,5,6],
    [7,8,9]
]

filter = [
    [1,1,1],
    [1,1,1],
    [1,1,1]
]

result = 0

for i in range(3):
    for j in range(3):
        result = result + image[i][j] * filter[i][j]

print("Convolution Output:", result)
```

---

# EXPERIMENT 9 – SALES FORECAST

**Aim / Problem Statement:** Given the sequence 10,20,30,40,50 predict the next value.

**Solution:**
```python
import numpy as np
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import SimpleRNN, Dense

data = np.array([10,20,30,40,50], dtype='float32') / 100

X = []
y = []

for i in range(3):
    X.append(data[i:i+2])
    y.append(data[i+2])

X = np.array(X).reshape(3,2,1)
y = np.array(y)

model = Sequential([
    SimpleRNN(8, input_shape=(2,1)),
    Dense(1)
])

model.compile(optimizer='adam', loss='mse')
model.fit(X, y, epochs=500, verbose=0)

test = np.array([[[0.4],[0.5]]])

prediction = model.predict(test, verbose=0)

print("Next Value:", round(float(prediction[0][0] * 100)))
```

---

# EXPERIMENT 10 – DATA COMPRESSION

**Aim / Problem Statement:** Reduce and reconstruct the dataset using PCA.

**Solution:**
```python
from sklearn.decomposition import PCA

X = [
    [1,2],
    [2,3],
    [3,4],
    [4,5]
]

pca = PCA(n_components=1)

reduced = pca.fit_transform(X)
reconstructed = pca.inverse_transform(reduced)

print("Reduced Data:")
print(reduced)

print("Reconstructed Data:")
print(reconstructed)
```

---

# EXPERIMENT 11 – SAFETY ALARM

**Aim / Problem Statement:** Activate the alarm unless both sensors are ON simultaneously.

**Solution:**
```python
from sklearn.linear_model import Perceptron

X = [[0,0], [0,1], [1,0], [1,1]]
y = [1,1,1,0]

model = Perceptron(max_iter=1000, tol=None)
model.fit(X, y)

print("Output:", model.predict(X))
```

---

# EXPERIMENT 12 – SILENT ROOM

**Aim / Problem Statement:** Generate output only when both sensors are OFF.

**Solution:**
```python
from sklearn.linear_model import Perceptron

X = [[0,0], [0,1], [1,0], [1,1]]
y = [1,0,0,0]

model = Perceptron(max_iter=1000, tol=None)
model.fit(X, y)

print("Output:", model.predict(X))
```

---

# EXPERIMENT 13 – PROMOTION PREDICTION

**Aim / Problem Statement:** Predict employee promotion based on performance rating.

**Solution:**
```python
from sklearn.neural_network import MLPClassifier
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline

X = [[1], [2], [3], [4], [5], [6]]
y = [0,0,0,1,1,1]

model = make_pipeline(
    StandardScaler(),
    MLPClassifier(
        hidden_layer_sizes=(4,),
        solver='lbfgs',
        max_iter=5000,
        random_state=42
    )
)

model.fit(X, y)

print("Output:", model.predict(X))
```

---

# EXPERIMENT 14 – LOAN APPROVAL

**Aim / Problem Statement:** Predict loan approval using monthly income.

**Solution:**
```python
from sklearn.neural_network import MLPClassifier
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline

X = [[10000], [15000], [20000], [30000], [40000], [50000]]
y = [0,0,0,1,1,1]

model = make_pipeline(
    StandardScaler(),
    MLPClassifier(
        hidden_layer_sizes=(4,),
        solver='lbfgs',
        max_iter=5000,
        random_state=42
    )
)

model.fit(X, y)

print("Output:", model.predict(X))
```

---

# EXPERIMENT 15 – PLACEMENT ELIGIBILITY

**Aim / Problem Statement:** Predict placement eligibility using CGPA.

**Solution:**
```python
from sklearn.neural_network import MLPClassifier
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline

X = [[4], [5], [6], [7], [8], [9]]
y = [0,0,0,1,1,1]

model = make_pipeline(
    StandardScaler(),
    MLPClassifier(
        hidden_layer_sizes=(4,),
        solver='lbfgs',
        max_iter=5000,
        random_state=42
    )
)

model.fit(X, y)

print("Output:", model.predict(X))
```

---

# EXPERIMENT 16 – SCHOLARSHIP SELECTION

**Aim / Problem Statement:** Predict scholarship selection using academic score.

**Solution:**
```python
from sklearn.linear_model import SGDClassifier
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline

X = [[40], [50], [60], [70], [80], [90]]
y = [0,0,0,1,1,1]

model = make_pipeline(
    StandardScaler(),
    SGDClassifier(
        loss='perceptron',
        max_iter=5000,
        tol=None,
        random_state=42
    )
)

model.fit(X, y)

print("Output:", model.predict(X))
```

---

# EXPERIMENT 17 – IMAGE PROCESSING

**Aim / Problem Statement:** Apply convolution on the given matrix using a 3x3 filter of ones.

**Solution:**
```python
image = [
    [2,1,0],
    [1,3,2],
    [0,2,4]
]

filter = [
    [1,1,1],
    [1,1,1],
    [1,1,1]
]

result = 0

for i in range(3):
    for j in range(3):
        result = result + image[i][j] * filter[i][j]

print("Convolution Output:", result)
```

---

# EXPERIMENT 18 – PRODUCTION FORECAST

**Aim / Problem Statement:** Given the sequence 5,10,15,20,25 predict the next value.

**Solution:**
```python
import numpy as np
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import SimpleRNN, Dense

data = np.array([5,10,15,20,25], dtype='float32') / 100

X = []
y = []

for i in range(3):
    X.append(data[i:i+2])
    y.append(data[i+2])

X = np.array(X).reshape(3,2,1)
y = np.array(y)

model = Sequential([
    SimpleRNN(8, input_shape=(2,1)),
    Dense(1)
])

model.compile(optimizer='adam', loss='mse')
model.fit(X, y, epochs=500, verbose=0)

test = np.array([[[0.2],[0.25]]])

prediction = model.predict(test, verbose=0)

print("Next Value:", round(float(prediction[0][0] * 100)))
```

---

# EXPERIMENT 19 – FEATURE REDUCTION

**Aim / Problem Statement:** Reduce Height and Weight data to one dimension.

**Solution:**
```python
from sklearn.decomposition import PCA

X = [
    [150,50],
    [155,55],
    [160,60],
    [165,65]
]

pca = PCA(n_components=1)

reduced = pca.fit_transform(X)

print("Reduced Data:")
print(reduced)
```
