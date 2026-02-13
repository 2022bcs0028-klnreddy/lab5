pipeline {
    agent any

    stages {

        stage('Print Student Info') {
            steps {
                sh '''
                echo "================================="
                echo "Name: KARRI LAKSHMI NARASIMHA REDDY"
                echo "Roll No: 2022BCS0028"
                echo "================================="
                '''
            }
        }

        stage('Create Virtual Environment') {
            steps {
                sh '''
                python3 -m venv venv
                source venv/bin/activate
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                source venv/bin/activate
                pip install scikit-learn
                '''
            }
        }

        stage('Train Dummy Model & Print Metrics') {
            steps {
                sh '''
                source venv/bin/activate
                python3 - <<EOF
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score

data = load_iris()
X_train, X_test, y_train, y_test = train_test_split(
    data.data, data.target, test_size=0.2, random_state=42
)

model = RandomForestClassifier()
model.fit(X_train, y_train)
preds = model.predict(X_test)

accuracy = accuracy_score(y_test, preds)

print("=================================")
print("Name: KARRI LAKSHMI NARASIMHA REDDY")
print("Roll No: 2022BCS0028")
print("Model Accuracy:", accuracy)
print("=================================")
EOF
                '''
            }
        }
    }
}
