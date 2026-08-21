# Vehicle Mileage MLOps — Complete How to Run Guide
**Debrupa Behera**

---

## The Golden Rule — You Do Nothing After Setup

```
CODE CHANGE → git push → GitHub Actions → tests → Docker → ECR → EKS → live ✅
You do: git push
System does: everything else

DATA DRIFT → Lambda runs daily → Evidently detects drift → email sent →
SageMaker Pipeline → pulls code from GitHub → trains on SageMaker →
new model to S3 → Docker → ECR → EKS → live ✅
You do: nothing
System does: everything
```

---

## What Is Already Done (from Google Colab)

```
✅ 7 notebooks ran in Google Colab
✅ Training data processed and saved to S3
✅ Best model trained and saved to S3

S3 bucket: vehicle-mileage-project
  raw/vehicle_mileage_raw.csv        ← original raw data
  data/06_encoded_tree.csv           ← for tree models
  data/06_encoded_linear.csv         ← for linear models
  data/06_feature_names.csv          ← feature list
  models/best_model.pkl              ← trained best model
  models/feature_names.pkl           ← feature names list
  models/model_metrics.json          ← MAPE, MAE, R2 etc
```

---

## Project Structure

```
vehicle-mileage-mlops/
├── src/
│   ├── preprocess.py     ← All cleaning + encoding (from NB2+NB3+NB6)
│   ├── train.py          ← Model training (from NB7)
│   ├── predict.py        ← Prediction function — loads model from S3
│   ├── app.py            ← Streamlit web app for insurance agents
│   └── api.py            ← FastAPI REST endpoint
├── monitoring/
│   ├── detect_drift.py   ← Evidently AI drift detection + email report
│   └── track_experiment.py ← MLflow experiment tracking
├── tests/
│   └── test_model.py     ← 8 automated tests
├── k8s/
│   ├── deployment.yml    ← Production (2 replicas)
│   └── deployment-uat.yml ← UAT (1 replica)
├── .github/workflows/
│   └── mlops_pipeline.yml ← CI/CD pipeline
├── pipeline/
│   └── sagemaker_pipeline.py ← SageMaker automated retraining
├── Dockerfile
├── requirements.txt
├── .env                  ← Your real AWS keys (gitignored — never pushed)
├── .env.example          ← Safe template (pushed to GitHub)
├── .gitignore
└── HOW_TO_RUN.md         ← This file
```

---

# PHASE 1 — Local Setup and Test

## Step 1 — Download and Open in VS Code

```bash
# Download and unzip vehicle-mileage-mlops.zip
# Right click → Extract All → Desktop
# Open VS Code → File → Open Folder → select vehicle-mileage-mlops
```

## Step 2 — Create Virtual Environment (Git Bash)

```bash
# Open Git Bash terminal in VS Code:
# Ctrl+Shift+P → Terminal: Select Default Profile → Git Bash
# Then Ctrl+` to open terminal

python -m venv venv
source venv/Scripts/activate        # Windows Git Bash
# source venv/bin/activate          # Mac/Linux

pip install -r requirements.txt
```

## Step 3 — Setup .env File

```bash
# The .env file is already in the zip with your real keys
# Just verify it exists:
cat .env

# Should show:
# AWS_ACCESS_KEY_ID=your-access-key-id
# AWS_SECRET_ACCESS_KEY=your-secret-access-key
# AWS_REGION=ap-south-1
# S3_BUCKET=vehicle-mileage-project
```

## Step 4 — Test the App Locally

```bash
# Test Streamlit app (loads model from S3)
streamlit run src/app.py
# Open http://localhost:8501 → fill form → click Predict → Ctrl+C

# Test FastAPI
python src/api.py
# Open http://localhost:8000/docs → test /predict endpoint → Ctrl+C
```

## Step 5 — Run All 8 Tests

```bash
pytest tests/test_model.py -v

# Expected output:
# test_model_exists_in_s3          PASSED
# test_model_loads                 PASSED
# test_prediction_returns_number   PASSED
# test_prediction_valid_range      PASSED
# test_risk_category_valid         PASSED
# test_premium_estimate_positive   PASSED
# test_rideshare_prediction_higher PASSED
# test_model_mape_below_threshold  PASSED
# 8 passed ✅
```

## Step 6 — Test Drift Detection Locally

```bash
python monitoring/detect_drift.py --email yourmail@gmail.com

# Expected output:
# Reference loaded: 49,502 rows
# Current loaded: 5,000 rows
# DRIFT: home_to_office_km    p=0.000000
# DRIFT: selling_price        p=0.000000
# DRIFT: annual_commute_km    p=0.000000
# Dataset drift: True ✅
# Report saved: drift_report_YYYYMMDD_HHMM.html ✅
```

---

# PHASE 2 — AWS Setup (One Time Only)

## Step 7 — Create AWS IAM User and Access Keys

```
1. Go to AWS Console → search IAM → click IAM
2. Left menu → Users → Create user
3. Username: mlops-user → Next
4. Attach policies directly → select these 4:
   ✅ AmazonS3FullAccess
   ✅ AmazonECR-FullAccess  (or AmazonEC2ContainerRegistryFullAccess)
   ✅ AmazonEKSFullAccess
   ✅ AmazonSageMakerFullAccess
5. Next → Create user
6. Click the user → Security credentials tab
7. Create access key → Application running outside AWS
8. Download .csv file — save it safely!
   Access Key ID:     YOUR-ACCESS-KEY
   Secret Access Key: YOUR-SECRET-ACCESS-KEY
```

## Step 8 — Install and Configure AWS CLI

```bash
# Download AWS CLI installer:
# https://awscli.amazonaws.com/AWSCLIV2.msi
# Install it → close terminal → open new terminal

# Verify installation
aws --version
# Should show: aws-cli/2.x.x

# Configure with your keys
aws configure
# AWS Access Key ID:     YOUR-ACCESS-KEY
# AWS Secret Access Key: YOUR-SECRET-ACCESS-KEY
# Default region name:   ap-south-1
# Default output format: json

# Test connection
aws s3 ls s3://vehicle-mileage-project/
# Should show your S3 files ✅
```

## Step 9 — Install eksctl and kubectl

```bash
# Install eksctl (for EKS cluster)
# Download from: https://github.com/weaveworks/eksctl/releases
# Windows: download eksctl_Windows_amd64.zip → extract → add to PATH

# OR using chocolatey:
choco install eksctl

# Install kubectl
# Download from: https://dl.k8s.io/release/v1.28.0/bin/windows/amd64/kubectl.exe
# Save to C:\kubectl\kubectl.exe → add to PATH

# OR using chocolatey:
choco install kubernetes-cli

# Verify both work
eksctl version
kubectl version --client
```

---

# PHASE 3 — GitHub Repository

## Step 10 — Push Code to GitHub

```bash
# First remove old git history if any
rm -rf .git

# Fresh start
git init
git add .
git commit -m "Initial commit — Vehicle Mileage MLOps pipeline"
git branch -M main
git remote add origin https://github.com/drsuresh8453/vehicles_miles_travelled.git
git push -u origin main --force
# ✅ Code on GitHub
```

---

# PHASE 4 — ECR Repository (Docker Image Storage)

## Step 11 — Create ECR Repository

```bash
# Create repository in AWS ECR
aws ecr create-repository \
    --repository-name vehicle-mileage \
    --region ap-south-1

# Output will show your ECR URL:
# 968603941077.dkr.ecr.ap-south-1.amazonaws.com/vehicle-mileage
```

## Step 12 — Build and Push Docker Image

⚠️ **Switch to mobile hotspot for Docker commands — office/home network may block ECR push**

```bash
# Build Docker image
docker build -t vehicle-mileage:v1.0 .

# Login to ECR
aws ecr get-login-password --region ap-south-1 | \
    docker login --username AWS --password-stdin \
    968603941077.dkr.ecr.ap-south-1.amazonaws.com

# Tag the image
docker tag vehicle-mileage:v1.0 \
    968603941077.dkr.ecr.ap-south-1.amazonaws.com/vehicle-mileage:latest

# Push to ECR
docker push \
    968603941077.dkr.ecr.ap-south-1.amazonaws.com/vehicle-mileage:latest

# Pushed ✅
```

---

# PHASE 5 — EKS Cluster (Kubernetes on AWS)

## Step 13 — Create EKS Cluster

⚠️ **Costs Rs 600-800/day. Delete after practice.**

```bash
# Create cluster — takes 15-20 minutes
eksctl create cluster \
    --name vehicle-mileage-cluster \
    --region ap-south-1 \
    --nodegroup-name workers \
    --node-type t3.medium \
    --nodes 2 \
    --nodes-min 1 \
    --nodes-max 3 \
    --managed

# Wait... then verify
kubectl get nodes
# Should show 2 nodes Ready ✅
```

## Step 14 — Update k8s YAML and Deploy

```bash
# Step 1 — Open k8s/deployment.yml in VS Code
# Find ACCOUNT_ID → replace with 968603941077 → save

# Step 2 — Push updated file to GitHub
git add k8s/deployment.yml
git commit -m "Update ECR account ID in deployment"
git push

# Step 3 — Connect kubectl to your EKS cluster
aws eks update-kubeconfig \
    --region ap-south-1 \
    --name vehicle-mileage-cluster

# Step 4 — Create AWS secrets in Kubernetes
kubectl create secret generic aws-secrets \
    --from-literal=aws-access-key-id=YOUR-ACCESS-KEY \
    --from-literal=aws-secret-access-key=YOUR-SECRET-ACCESS-KEY

# Step 5 — Deploy application
kubectl apply -f k8s/deployment.yml
kubectl get pods
kubectl get service vehicle-mileage-service

# Get external URL — open browser → http://EXTERNAL-IP:8501
# App is LIVE on AWS! 🎉
```

---

# PHASE 6 — GitHub Actions Secrets (CI/CD)

## Step 15 — Add GitHub Secrets

```
Go to: https://github.com/drsuresh8453/vmt/settings/secrets/actions
Click "New repository secret" — add all 7 one by one:

Name                      Value
──────────────────────────────────────────────────────────────────
AWS_ACCESS_KEY_ID         YOUR_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY     YOUR_SECRET_ACCESS_KEY
AWS_REGION                ap-south-1
S3_BUCKET                 vehicle-mileage-project
ECR_REGISTRY              NUMBER.dkr.ecr.ap-south-1.amazonaws.com
ECR_REPOSITORY            vehicle-mileage
EKS_CLUSTER_NAME          vehicle-mileage-cluster

⚠️ All 7 secrets must be added — GitHub Actions will fail without them!
```

## Step 15b — Fix Deprecated GitHub Actions Versions

```bash
# Open .github/workflows/mlops_pipeline.yml in VS Code
# Find and update these lines:
#   actions/checkout@v3        → actions/checkout@v4
#   actions/upload-artifact@v3 → actions/upload-artifact@v4

# Save then push:
git add .github/workflows/mlops_pipeline.yml
git commit -m "Fix deprecated GitHub Actions versions"
git push
```
git commit --amend --no-edit
## Step 16 — Verify CI/CD Pipeline Runs

```bash
# Make any small change — e.g. add a comment in src/train.py
git add .
git commit -m "Test CI/CD pipeline trigger"
git push

# Go to GitHub → Actions tab
# You will see: Vehicle Mileage MLOps Pipeline running
# ✅ Run Tests (8 tests)
# ✅ Build and Push Docker
# ✅ Deploy to EKS
# Every future git push triggers this automatically ✅
```

---

# PHASE 7 — S3 Data Setup for Drift Detection

## Step 17 — Upload Reference Baseline

```bash
# The training data is already in S3 at data/06_encoded_tree.csv
# Copy it as reference baseline:
aws s3 cp \
    s3://vehicle-mileage-project/data/06_encoded_tree.csv \
    s3://vehicle-mileage-project/reference/training_reference.csv

echo "Reference baseline uploaded ✅"

# Upload drifted new policies data (already in zip at data/current/)
aws s3 cp data/current/new_policies.csv \
    s3://vehicle-mileage-project/data/new_policies.csv

echo "New policies uploaded ✅"
```

## Step 18 — Verify S3 Structure

```bash
aws s3 ls s3://vehicle-mileage-project/ --recursive

# Should show:
# data/06_encoded_tree.csv          ← model training data
# data/new_policies.csv             ← new drifted data
# reference/training_reference.csv  ← baseline for drift
# models/best_model.pkl             ← trained model
# models/feature_names.pkl          ← feature list
# models/model_metrics.json         ← MAPE, MAE etc
```

---

# PHASE 8 — SNS Email Alerts

## Step 19 — Create SNS Topic and Subscribe Email

```bash
# Create SNS topic
aws sns create-topic \
    --name mlops-alerts \
    --region ap-south-1
# Note the TopicArn from output:
# arn:aws:sns:ap-south-1:968603941077:mlops-alerts

# Subscribe your email
aws sns subscribe \
    --topic-arn arn:aws:sns:ap-south-1:968603941077:mlops-alerts \
    --protocol email \
    --notification-endpoint drsuresh8453@gmail.com

# Check email inbox → click CONFIRM SUBSCRIPTION link ✅
```

---

# PHASE 9 — Lambda + EventBridge (Daily Drift Check)

## Step 20 — Create Lambda Function

```
1. AWS Console → Lambda → Create function
2. Settings:
   Name    → vehicle-mileage-drift-checker
   Runtime → Python 3.10
   Role    → Create new role with basic Lambda permissions
3. Click Create function
4. Paste the lambda_handler code from monitoring/detect_drift.py
5. Click Deploy ✅
```

## Step 21 — Add Lambda Permissions

```
Lambda → vehicle-mileage-drift-checker
→ Configuration → Permissions → click role name
→ Add permissions → Attach policies:
   ✅ AmazonS3FullAccess
   ✅ AmazonSageMakerFullAccess
   ✅ AmazonSNSFullAccess
```

## Step 22 — Add Environment Variables to Lambda

```
Lambda → Configuration → Environment variables → Edit → Add:
   SNS_TOPIC_ARN → arn:aws:sns:ap-south-1:968603941077:mlops-alerts
   ALERT_EMAIL   → drsuresh8453@gmail.com
   S3_BUCKET     → vehicle-mileage-project
   AWS_REGION    → ap-south-1
```

## Step 23 — Create EventBridge Schedule

```
AWS Console → EventBridge → Schedules → Create schedule:
   Name     → daily-vehicle-drift-check
   Schedule → Recurring schedule
   Cron     → 0 2 * * ? *   (daily at 2am UTC = 7:30am IST)
   Target   → Lambda function
   Select   → vehicle-mileage-drift-checker
   Click Create schedule ✅

Now every day at 7:30am IST — drift check runs automatically.
If drift found → SageMaker Pipeline retrains → new model deployed.
You do nothing. ✅
```

---

# PHASE 10 — SageMaker Pipeline (Automated Retraining)

## Step 24 — Create SageMaker Notebook

```
1. AWS Console → SageMaker AI → Notebooks
2. Create notebook instance:
   Name          → vehicle-mileage-notebook
   Instance type → ml.t3.medium
   IAM role      → Create new role → Any S3 → Create role
3. Click Create notebook instance
4. Wait 3-5 minutes → InService ✅
5. Click Open JupyterLab → File → New → Terminal
```

## Step 25 — Clone Code and Setup Pipeline

```bash
# Inside SageMaker terminal:
git clone https://github.com/drsuresh8453/vehicles_miles_travelled.git
cd vehicles_miles_travelled
pip install -r requirements.txt

# Open pipeline/sagemaker_pipeline.py
# Replace YOUR_USERNAME with: drsuresh8453
# Save the file

# Create the pipeline — run once only
python pipeline/sagemaker_pipeline.py
# Pipeline created: vehicle-mileage-pipeline ✅
# Runs automatically when triggered by Lambda/EventBridge
```

## Step 26 — Stop SageMaker Notebook

⚠️ **ml.t3.medium costs Rs 5/hour. Always stop after use.**

```
AWS Console → SageMaker → Notebooks → select → Stop
```

---

# PHASE 11 — Full Loop Test

## Step 27 — Test Trigger 1 (Code Change → Auto Deploy)

```bash
# Make any small change — add a comment in src/train.py → save
git add .
git commit -m "Test CI/CD pipeline trigger"
git push

# Watch GitHub Actions:
# ✅ Tests run (8 tests)
# ✅ Docker image built
# ✅ Pushed to ECR
# ✅ EKS rolling update
# ✅ New code live
# You did only: git push ✅
```

## Step 28 — Test Trigger 2 (Data Drift → Auto Retrain)

```bash
# Run drift detection manually to test
python monitoring/detect_drift.py --email drsuresh8453@gmail.com

# You will see:
# DRIFT: home_to_office_km    p=0.000000  ← drifted!
# DRIFT: daily_trips          p=0.000000  ← drifted!
# Dataset drift: True
# Report saved: drift_report_YYYYMMDD.html ✅
# SageMaker trigger attempted ✅

# OR trigger Lambda manually:
# AWS Console → Lambda → vehicle-mileage-drift-checker → Test
# Create test event → {} → Test
```

---

# PHASE 12 — Monitor Everything

```bash
# EKS Pods
kubectl get pods -l app=vehicle-mileage
kubectl logs <pod-name>

# Get app URL
kubectl get service vehicle-mileage-service

# Drift Reports in S3
aws s3 ls s3://vehicle-mileage-project/reports/

# MLflow Experiments
export MLFLOW_TRACKING_URI=s3://vehicle-mileage-project/mlflow
mlflow ui
# Open http://localhost:5000
```

---

# PHASE 13 — Cleanup (Save Cost)

```bash
# ⚠️ Delete EKS cluster when done practicing (Rs 600-800/day)
eksctl delete cluster \
    --name vehicle-mileage-cluster \
    --region ap-south-1

# Delete ECR repository
aws ecr delete-repository \
    --repository-name vehicle-mileage \
    --region ap-south-1 \
    --force

# Stop SageMaker notebook
# AWS Console → SageMaker → Notebooks → Stop

# Delete Lambda and EventBridge
# AWS Console → Lambda → Delete
# AWS Console → EventBridge → Delete

# Keep S3 (cheap — stores model and data)
# Keep GitHub (free)
```

---

# All Commands Quick Reference

```bash
# ── Local ──────────────────────────────────────────────────────
python -m venv venv && source venv/Scripts/activate
pip install -r requirements.txt
streamlit run src/app.py
python src/api.py
pytest tests/test_model.py -v
python monitoring/detect_drift.py --email drsuresh8453@gmail.com

# ── Git ────────────────────────────────────────────────────────
git add . && git commit -m "message" && git push

# ── S3 ────────────────────────────────────────────────────────
aws s3 ls s3://vehicle-mileage-project/ --recursive
aws s3 cp your_file.csv s3://vehicle-mileage-project/data/new_policies.csv

# ── ECR ───────────────────────────────────────────────────────
aws ecr create-repository --repository-name vehicle-mileage --region ap-south-1
aws ecr get-login-password --region ap-south-1 | \
    docker login --username AWS --password-stdin \
    968603941077.dkr.ecr.ap-south-1.amazonaws.com
docker build -t vehicle-mileage:v1.0 .
docker tag vehicle-mileage:v1.0 \
    968603941077.dkr.ecr.ap-south-1.amazonaws.com/vehicle-mileage:latest
docker push \
    968603941077.dkr.ecr.ap-south-1.amazonaws.com/vehicle-mileage:latest

# ── EKS ───────────────────────────────────────────────────────
eksctl create cluster --name vehicle-mileage-cluster --region ap-south-1 \
    --nodegroup-name workers --node-type t3.medium --nodes 2 --managed
aws eks update-kubeconfig --region ap-south-1 --name vehicle-mileage-cluster
kubectl apply -f k8s/deployment.yml
kubectl get pods
kubectl get service vehicle-mileage-service
kubectl rollout status deployment/vehicle-mileage-app

# ── Cleanup ────────────────────────────────────────────────────
eksctl delete cluster --name vehicle-mileage-cluster --region ap-south-1
```

---

# The Complete Automated Flow Summary

```
ONE TIME SETUP:
  ✅ GitHub repo
  ✅ ECR repository
  ✅ EKS cluster
  ✅ S3 baseline data
  ✅ SageMaker Pipeline
  ✅ Lambda + EventBridge
  ✅ SNS email alerts

AFTER SETUP — FULLY AUTOMATED:

YOU: git push
SYSTEM:
  → Tests run (8 automated tests)
  → Docker image built with new code
  → Pushed to ECR
  → EKS rolling update (zero downtime)
  → New code live ✅

YOU: upload new data to S3/data/new_policies.csv
SYSTEM:
  → Lambda checks drift next day at 7:30am IST
  → Evidently AI generates drift report
  → Report sent to your email ✅
  → If drift: SageMaker Pipeline triggered
  → Pulls latest code from GitHub
  → Trains on new data in SageMaker
  → Evaluates new vs old model
  → If better: saves to S3
  → Triggers GitHub Actions
  → Docker build → ECR → EKS
  → New better model live ✅

YOU: nothing (happens automatically)
SYSTEM:
  → Lambda runs daily at 7:30am IST
  → Drift check every day
  → Email report sent regardless of drift
  → If drift found: full retrain pipeline
```

---

**Debrupa Behera**
**DV Analytics — Industry MLOps Projects Series**
