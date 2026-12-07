# Muhammad Ibrahim Ghauri

Final-year BS Data Science student at FAST-NUCES, Islamabad. I work on machine learning systems end to
end: experiments that can be reproduced from their logs, and the Python services that put models to use.

Looking for junior ML, AI engineering, data science and data engineering roles.

## Selected work

**[CAPRI: federated unlearning for intrusion detection](https://github.com/ibrahimghauri009/capri-federated-unlearning-ids)**
Measures how much attack-family detection a federated intrusion detection system loses when the only
client holding that family leaves, predicts the loss before deletion, and repairs it from a small
exemplar set. 115 logged federated runs on two IoT datasets; every number in the paper is regenerated
from the logs. PyTorch · statsmodels · LaTeX ·
[paper PDF](https://github.com/ibrahimghauri009/capri-federated-unlearning-ids/blob/main/paper/main.pdf)

**[Robust diabetic retinopathy lesion segmentation](https://github.com/ibrahimghauri009/wfdenet-dr-robustness)** (with Okasha Yamin)
Rebuilt WFDENet (Pattern Recognition, 2026) and tested it on dim, blurred, low-resolution and noisy eye
photos. Sensor noise cut Dice from 64 to 12; training the same network on degraded photos brought it back
to 46. A matched comparison with bootstrap confidence intervals showed our new modules added no
significant gain. PyTorch · IDRiD · DDR

**[Business Registry Consensus API](https://github.com/ibrahimghauri009/business-registry-consensus-api)**
Looks up company registrations across three public registers (Companies House, GLEIF, OpenCorporates),
reconciles them by weighted consensus and stores results in PostgreSQL with TTL-based lifecycle.
FastAPI · PostgreSQL · Docker · 127 pytest tests

**[Contract Risk Analyzer](https://github.com/ibrahimghauri009/contract-risk-analyzer)** · [live demo](https://contract-risk-analyzer2.streamlit.app/)
Clause retrieval over commercial contracts (dense + BM25 + cross-encoder reranking) and clause-type
classification on CUAD, with a FastAPI service and Streamlit UI.
sentence-transformers · scikit-learn · FastAPI · Streamlit

**[LIFELINE: algorithmic relief-command engine](https://github.com/ibrahimghauri009/lifeline-relief-engine)** (team of 3)
Plans disaster relief day by day by solving 9 decision problems (knapsack, shortest paths, KMP, Huffman,
MST, Held-Karp, DPLL, Karatsuba), each benchmarked against a baseline; growth rates predicted before
measuring. I owned the scheduling, queue and string modules and the 218-test suite. Python · pytest

**[Retail data warehouse with MESHJOIN](https://github.com/ibrahimghauri009/retail-data-warehouse-meshjoin)**
Near-real-time ETL that joins a live sales stream with master data (MESHJOIN, with load shedding) and
loads a MySQL star schema; 20 OLAP queries on top. Python threads · MySQL

### Also

- [multimodal-vector-search](https://github.com/ibrahimghauri009/multimodal-vector-search): CLIP embeddings in Pinecone and MongoDB Atlas for image similarity, training-free KNN classification and text-to-image search
- [blood-pressure-analysis](https://github.com/ibrahimghauri009/blood-pressure-analysis): matching Python and R pipelines; five routine risk factors explain under 2% of systolic blood pressure variance
- [numpy-canny-inspection](https://github.com/ibrahimghauri009/numpy-canny-inspection): convolution, filtering and a 4-stage Canny edge detector written from scratch in NumPy, applied to PCB flaws and concrete cracks
- [posix-tick-pipeline](https://github.com/ibrahimghauri009/posix-tick-pipeline): multi-process, multi-threaded C pipeline using FIFOs, POSIX shared memory and a semaphore-guarded bounded queue (team project)
- [rideflow-db](https://github.com/ibrahimghauri009/rideflow-db): ride-hailing database with triggers, stored procedures and views behind a Flask API (team project)

## Experience

- Digital Dev Intern, NETSOL Technologies (Lahore), Jul–Aug 2026

## Tools used in these projects

Python, PyTorch, scikit-learn, pandas, NumPy, R, FastAPI, Flask, PostgreSQL, MySQL, Docker, Pinecone, MongoDB Atlas, pytest, C (POSIX)

## Contact

[ibrahimghauri47@gmail.com](mailto:ibrahimghauri47@gmail.com) · [LinkedIn](https://www.linkedin.com/in/ibrahim-ghauri/)
