#Paste this into your `README.md`:

````md
# Credit Card Fraud Detection with Scikit-Learn

This project demonstrates a simple fraud detection workflow using **Scikit-Learn** and **Deephaven**.

It does the following:
- prepares and explores the credit card transaction dataset,
- trains an unsupervised **DBSCAN** model,
- replays test transactions in near real time,
- predicts possible fraud from live/replayed data.

The repository currently contains:
- `data/notebooks/data_preparation.py`
- `data/notebooks/train_model.py`
- `data/notebooks/real_time_fraud_detection.py`
- `requirements.txt`
- `Dockerfile`
- `docker-compose.yml`
- `start.sh` :contentReference[oaicite:0]{index=0}

## Project Structure

```text
scikit-learn-creditcard-fraud-detection-model/
│
├── data/
│   └── notebooks/
│       ├── data_preparation.py
│       ├── train_model.py
│       └── real_time_fraud_detection.py
│
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── start.sh
└── README.md
````

## Requirements

Before running the project, install:

* Python 3.10 or later
* Docker Desktop
* Git
* VS Code (optional)

The current `requirements.txt` includes `sklearn`, and the Docker image is built on `ghcr.io/deephaven/server:0.12.0`. ([GitHub][1])

## Dataset

This project reads the dataset directly from Deephaven’s hosted CSV source, so you do not need to manually download the dataset first. The scripts call `read_csv(...)` on a hosted `creditcard.csv` file. ([GitHub][2])

## How the Project Works

### 1. Data Preparation

`data_preparation.py`:

* loads the credit card dataset,
* visualizes selected columns such as `V4`, `V12`, and `V14`,
* filters the dataset,
* creates training and test subsets,
* computes nearest-neighbor distances to inspect the DBSCAN elbow. ([GitHub][2])

### 2. Model Training

`train_model.py`:

* loads the dataset,
* creates train/test splits,
* adds timestamps for replay,
* trains a **DBSCAN** clustering model with `eps=1` and `min_samples=10`,
* reports correct and incorrect fraud predictions. ([GitHub][3])

### 3. Real-Time Fraud Detection

`real_time_fraud_detection.py`:

* replays the test dataset using Deephaven’s `TableReplayer`,
* predicts fraud on streaming/replayed rows,
* separates correct predictions, false positives, and false negatives. ([GitHub][4])

## Option 1: Run with Docker (Recommended)

This repository already includes a `Dockerfile` and `docker-compose.yml`, so Docker is the easiest way to run the project. The compose setup starts Deephaven server, web UI, gRPC proxy, and Envoy, and maps port `10000` by default. ([GitHub][5])

### Step 1: Clone the repository

```bash
git clone https://github.com/chinmaysuryawanshi35-max/scikit-learn-creditcard-fraud-detection-model.git
cd scikit-learn-creditcard-fraud-detection-model
```

### Step 2: Build the Docker image

```bash
docker build -t deephaven-examples/scikit-learn-creditcard-fraud-detection .
```

### Step 3: Start the services

```bash
docker compose up --build
```

### Step 4: Open the app in your browser

Open:

```text
http://localhost:10000
```

### Step 5: Run the notebooks/scripts

Inside Deephaven, open the files from:

```text
data/notebooks/
```

Run them in this order:

1. `data_preparation.py`
2. `train_model.py`
3. `real_time_fraud_detection.py`

This order matters because the later scripts depend on variables and objects created earlier, such as the prepared data, trained model state, and replay tables. ([GitHub][2])

## Option 2: Run with the Provided Shell Script

The repository includes a `start.sh` file intended to build the Docker image and run Docker Compose. Right now it contains the build and compose commands together. ([GitHub][6])

Run:

```bash
sh start.sh
```

If needed, you can replace the contents of `start.sh` with this cleaner version:

```bash
#!/bin/sh
docker build --tag deephaven-examples/scikit-learn-creditcard-fraud-detection .
docker compose up --build
```

## Option 3: Run Manually Without Docker

This project is designed around Deephaven, so Docker is the recommended method. The Python scripts import Deephaven modules such as:

* `deephaven.pandas`
* `deephaven.plot`
* `deephaven.replay`
* `deephaven.learn` ([GitHub][2])

Because of that, running the scripts directly with plain Python will not work unless you set up a Deephaven-compatible environment yourself.

If you still want a local Python environment for basic package installation, use:

### Step 1: Create a virtual environment

#### Windows PowerShell

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

#### macOS/Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 2: Install dependencies

```bash
pip install -r requirements.txt
```

## Default Port

The application is exposed on port `10000` by default through the Envoy service in `docker-compose.yml`. ([GitHub][7])

Open:

```text
http://localhost:10000
```

## Stopping the Application

To stop the running containers:

```bash
docker compose down
```

## Common Issues

### Docker is not installed

Install Docker Desktop and make sure it is running before using `docker build` or `docker compose up`.

### Port 10000 is already in use

Change the port in `docker-compose.yml`:

```yaml
ports:
  - "10001:10000"
```

Then open:

```text
http://localhost:10001
```

### `docker compose` not recognized

Try:

```bash
docker-compose up --build
```

if your system uses the older Docker Compose command.

### Scripts do not run in plain Python

This is expected because the scripts depend on Deephaven-specific modules and runtime features. ([GitHub][2])

## Quick Start

```bash
git clone https://github.com/chinmaysuryawanshi35-max/scikit-learn-creditcard-fraud-detection-model.git
cd scikit-learn-creditcard-fraud-detection-model
docker build -t deephaven-examples/scikit-learn-creditcard-fraud-detection .
docker compose up --build
```

Then open:

```text
http://localhost:10000
```

and run:

1. `data_preparation.py`
2. `train_model.py`
3. `real_time_fraud_detection.py`

## Notes

* This project was built for **Deephaven Community Core v0.12.0**. ([GitHub][8])
* The model used is **DBSCAN**, an unsupervised clustering algorithm. ([GitHub][8])
* The dataset is loaded from a remote CSV URL at runtime. ([GitHub][2])

```

One small correction: your repo name says **scikit-learn**, but your current README heading says **SciKit-Learn**. The standard capitalization is **Scikit-Learn**. :contentReference[oaicite:15]{index=15}

I can also turn this into a shorter, polished `README.md` version with badges and better formatting.
::contentReference[oaicite:16]{index=16}
```

[1]: https://raw.githubusercontent.com/chinmaysuryawanshi35-max/scikit-learn-creditcard-fraud-detection-model/master/requirements.txt "raw.githubusercontent.com"
[2]: https://raw.githubusercontent.com/chinmaysuryawanshi35-max/scikit-learn-creditcard-fraud-detection-model/master/data/notebooks/data_preparation.py "raw.githubusercontent.com"
[3]: https://raw.githubusercontent.com/chinmaysuryawanshi35-max/scikit-learn-creditcard-fraud-detection-model/master/data/notebooks/train_model.py "raw.githubusercontent.com"
[4]: https://raw.githubusercontent.com/chinmaysuryawanshi35-max/scikit-learn-creditcard-fraud-detection-model/master/data/notebooks/real_time_fraud_detection.py "raw.githubusercontent.com"
[5]: https://raw.githubusercontent.com/chinmaysuryawanshi35-max/scikit-learn-creditcard-fraud-detection-model/master/Dockerfile "raw.githubusercontent.com"
[6]: https://raw.githubusercontent.com/chinmaysuryawanshi35-max/scikit-learn-creditcard-fraud-detection-model/master/start.sh "raw.githubusercontent.com"
[7]: https://raw.githubusercontent.com/chinmaysuryawanshi35-max/scikit-learn-creditcard-fraud-detection-model/master/docker-compose.yml "raw.githubusercontent.com"
[8]: https://github.com/chinmaysuryawanshi35-max/scikit-learn-creditcard-fraud-detection-model/tree/master "GitHub - chinmaysuryawanshi35-max/scikit-learn-creditcard-fraud-detection-model · GitHub"
