<div align="center">
  <img src="https://github.com/user-attachments/assets/080b07b8-3961-4e10-a05c-69262d7522ed" height="317" alt="image"  /> 
</div>

<div align="center">
  <h1>TALON</h1>
  <p><strong>Tampering and Anomaly Locator and Operational Net</strong></p>
</div>

<hr>

<div align="center">
  <a href="https://youtu.be/Hxg2021K0fc">
    <img src="https://img.shields.io/badge/Watch%20App%20Demo-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch App Demo with Timestaps " />
  </a>
  <a href="https://www.notion.so/REPLACE_WITH_TALON_MODULE_DOCUMENTATION">
    <img src="https://img.shields.io/badge/Module--Wise%20Documentation-000000?style=for-the-badge&logo=notion&logoColor=white" alt="Module-wise documentation" />
  </a>
  <br>
  <p><strong>Video timestamps are available in the YouTube description.</p>
</div>

## <b> You are not allowed to clone the repository and modify the application or fork without prior permission ! </b>

## Table of Contents

### Overview
- [Introduction](#introduction)
- [Application Workflow](#application-workflow)
- [Runtime Components](#runtime-components)

### Key Innovations
- [Cross-Session Identity Intelligence (CSII)](#csii)
- [Geopol — Geospatial Intelligence](#geopol)
- [Sarvam 105B Reasoning Layer](#sarvam-105b)
- [Tamper-Evident Audit Ledger](#tamper-evident-audit-ledger)

### Modules
- [Module 1: OCR, PDF Rasterization & MRZ](#module-1-ocr)
- [Module 2: Document Classifiers & Validators](#module-2-document-classifiers)
- [Module 3: Tampering & Forgery Detection](#module-3-tampering)
- [Module 4: Face Verification](#module-4-face-verification)
- [Module 5: Government Integrations](#module-5-integrations)

### Model Performance
- [Deep Learning Model Metrics](#deep-learning-model-metrics)
- [Passport Classifier Benchmark](#passport-classifier-benchmark)
- [Aadhaar Classifier Status](#aadhaar-classifier-status)
- [OCR & MRZ Evaluation Plan](#ocr-mrz-evaluation)

### Architecture
- [Data Model & Database Schema](#data-model-database-schema)
- [Deployment & Security Direction](#deployment-security-direction)

### Security
- [Security Practices](#security)
- [Implemented Security Measures](#implemented-security-measures)
- [Proposed Production Security](#proposed-production-security)
- [Blockchain / Distributed Audit Layer](#blockchain-distributed-audit-layer)
- [Defence-in-Depth Security Model](#defence-in-depth-security-model)

### Database 
- [Database overview](#overview)
- [Database Design and Schema ](#database-design)
- [Database Tradeoff](#database-tradeoffs) 

### Getting Started
- [Repository Structure](#repository-structure)
- [Local Development](#local-development)

### Reference
- [Current Limitations](#current-limitations)
- [Demo Q&A Preparation](#demo-qa-preparation)
- [Project Identity](#project-identity)

## Introduction
TALON is an AI-assisted identity and travel-document screening platform for border, airport, immigration, and high-risk checkpoint environments. It combines document classification, OCR extraction, MRZ validation, face comparison, evidence review, CSII relationship analysis, Geopol movement visualization, and a tamper-evident audit trail into one officer-facing workflow.

The system is designed as decision support. It does not replace an authorized officer, immigration database, passport authority, or legal verification process. TALON surfaces evidence, inconsistencies, confidence scores, and audit records so that a human reviewer can make faster and more consistent screening decisions.


## Applicaition Workflow 

<img width="1027" height="646" alt="Picture1" src="https://github.com/user-attachments/assets/aef80e5a-9e83-426e-8449-e9378d8b73c0" />


### Runtime Components

| Layer | Current implementation | Production direction |
|---|---|---|
| Frontend | React 18, Vite, MapLibre, React Flow, local session store | Authenticated officer console with central API state |
| Backend | FastAPI, OCR/document processing, Rekognition integration, chat endpoint | Containerized backend with controlled network and secrets |
| Classification | Aadhaar notebook/artifacts where available; passport runtime path uses HOG + scikit-learn RandomForest; passport research notebook uses Keras/TensorFlow CNN | Versioned model registry and repeatable training/evaluation jobs |
| OCR | Tesseract OCR with PDF rasterization support through Poppler | OCR worker with queueing, retry, and document-quality scoring |
| MRZ | Client-side MRZ parser for passport-style MRZ text | Backend MRZ worker with issuer rules and field contradiction checks |
| Face comparison | AWS Rekognition DetectFaces and CompareFaces | Rekognition or approved sovereign biometric service behind backend only |
| CSII | Synthetic demo graph layer | Authorized integrations with identity and travel-intelligence systems |
| Geopol | Synthetic checkpoint map and travel trail | Event-backed checkpoint heatmaps and individual movement timelines |
| Storage | Browser/local demo store and optional Azure Blob staging | S3/MinIO/NIC storage with encryption, object hashes, retention and legal hold |
| Database | Separate MySQL schema package under `database/` | MySQL/PostgreSQL system of record integrated into backend |
| Audit | Frontend hash-chained audit events for demo | Backend append-only hash-chained audit ledger with external anchoring |


# OCR and PDF Rasterization and MRZ | MODULE 1 
TALON uses OCR to convert uploaded identity documents into searchable text and structured fields. For image uploads such as JPG, PNG, JPEG, and WebP, the backend opens the file with Pillow and runs Tesseract OCR directly on the image. The extracted text is then scanned for document-specific patterns such as PAN numbers, Aadhaar numbers, holder name, date of birth, gender, and other identity fields.

For PDF uploads, TALON first tries to read embedded text using `pdfplumber`. This works for digitally generated PDFs where text is already stored inside the file. If no embedded text is found, the system treats the PDF as a scanned document and rasterizes the first pages into images using `pdf2image` and Poppler. These rendered page images are then passed to Tesseract OCR in the same way as normal image uploads.

| Module | Metric to report | How to compute |
|---|---|---|
| OCR full text | Character error rate and word error rate | Compare OCR output against manually prepared transcripts |
| OCR fields | Field accuracy | Compare name, DOB, nationality, document number, expiry fields |
| MRZ detection | Detection recall | Count documents where an MRZ exists and parser finds it |
| MRZ validation | Check-digit pass rate | Verify MRZ check digits and parser issues |
| OCR-MRZ consistency | Contradiction rate | Compare visual fields against parsed MRZ fields |


The OCR output is used by later verification stages. It helps identify the document type, extract structured metadata, detect Aadhaar or PAN patterns, parse MRZ text for passports, and provide text evidence to the classifier fallback logic when image models cannot run. For PDFs, rasterization also supports QR-code extraction and image-model classification by converting the PDF page into a standard image representation.

# Document classifiers and Validators | MODULE 2 
The TALON Document Classification Module is responsible for identifying the type of identity document submitted to the system before any document-specific verification, extraction, or forensic analysis is performed.
Identity documents such as Aadhaar cards and passports contain highly sensitive personal information, and their visual structures can vary significantly because of differences in document versions, image quality, camera angle, lighting conditions, backgrounds, partial occlusion, scanning artifacts, and physical wear.
For TALON, document classification is therefore treated as more than a conventional image-classification problem. It acts as the first intelligent routing layer of the document verification pipeline.
Once TALON determines the document category, the uploaded image can be forwarded to a specialized processing pipeline designed specifically for that document type.


# Deep Learning models metrices

### Passport Classifier - Keras/TensorFlow Notebook Benchmark
<img width="859" height="706" alt="image" src="https://github.com/user-attachments/assets/b213da87-6bb9-4cbb-a112-a0756da12abc" />


Source: `models/Passport classfier/passport_classifier.ipynb`

<img width="1233" height="497" alt="image" src="https://github.com/user-attachments/assets/ac4f1be8-3366-4dc2-a98e-b5444c43a993" />


## Per-class results from the notebook:
<img width="1197" height="122" alt="image" src="https://github.com/user-attachments/assets/871e15b3-622e-413b-9520-456ae3dfaa5c" />


## Training trace:

<img width="1195" height="442" alt="image" src="https://github.com/user-attachments/assets/b7b698b2-db61-44d0-b713-7e4d738636d8" />

### Aadhaar Classifier - Notebook and Runtime Status

Source: `models/Aadhar Classifier/Aadhar.ipynb'

<img width="2172" height="724" alt="img4" src="https://github.com/user-attachments/assets/76466a66-87cd-4b18-b188-85d2f582d133" />

# TAMPERING AND FORGERY DETECTION | MODULE 3 
TALON proposes a specialized multi-model deep learning approach for document tampering detection instead of relying on a single generic forgery detector. The system is designed around four dedicated models, each focusing on a different class of manipulation: stamp tampering, material/physical document tampering, face or photograph tampering, and text tampering. Each model independently analyses the document for anomalies within its area of specialization, after which their outputs are combined to produce a more reliable overall tampering assessment. This ensemble-style approach allows TALON to detect both isolated modifications and complex forged documents where multiple elements may have been altered simultaneously, providing a stronger and more explainable basis for downstream risk analysis.
### Key Dataset utilized 
• Multi-Country Passport Dataset
• MIDV-2020 (La Rochelle University)
• FMIDV (La Rochelle University )
• IdNet

If TALON is accepted for real-world deployment, the system will be further trained, refined, and validated using authorized real-world government datasets representing genuine passports and identity documents across different regions, formats, scan qualities, lighting conditions, stamps, physical wear, and verified tampering cases. These datasets would be used to improve the accuracy and robustness of the OCR, MRZ, face comparison, CSII, and specialized forensic models while reducing false positives and false negatives. The four forensic models would undergo continuous calibration, threshold tuning, confidence evaluation, and periodic revalidation, with uncertain or borderline cases routed to human reviewers instead of being automatically accepted or rejected.





# FACE VERIFICATION | MODULE 4
<p align="center">
<src="https://github.com/deepinsight/insightface">
<img width="1098" height="442" alt="image" src="https://github.com/user-attachments/assets/968ecb43-3db6-47a1-886f-4adcd7bc7105" />
![Uploading image.png…]()

**Status:** The face module is being migrated to a fully local, open-source engine built on [InsightFace](https://github.com/deepinsight/insightface). This section describes the target design. Update the status when the code lands.

Module 4 detects the face on the document, captures the live face, checks that it is a real person, and compares the two. In the target design, all processing happens inside the checkpoint network and no image, crop, embedding or score leaves it.

## Migration from AWS Rekognition to InsightFace

| Function | Prototype (AWS) | Target (local, open source) |
|---|---|---|
| Face detection | Rekognition `DetectFaces` | InsightFace SCRFD detector with 5-point landmarks |
| Face comparison | Rekognition `CompareFaces` (similarity 0-100) | InsightFace ArcFace 512-d embeddings, cosine similarity, threshold calibrated on our own document-versus-live pairs |
| Liveness | Not covered by the prototype call path | InsightFace RGB liveness addon (to be validated), with MiniFASNet as fallback; separate gate before comparison |
| Media storage | S3 staging | Self-hosted MinIO / encrypted local storage |
| Runtime | AWS-hosted API over the internet | ONNX Runtime on the local CPU or GPU node, no outbound network |
| Data leaving the network | Images sent to AWS | None |

TALON is built on InsightFace's open-source detection and recognition work (SCRFD, ArcFace). We evaluate InsightFace's self-hosted server as an alternative to running the library directly inside our backend.

## Pipeline

Each stage writes its own result to the session evidence record.

1. **Quality gate:** reject blurry, occluded, small or poorly lit frames and ask for a recapture.
2. **Detection and alignment:** SCRFD (InsightFace `buffalo_l`) on the document scan and the live frame, aligned using five landmarks.
3. **Liveness (presentation-attack detection):** run on the live capture before any comparison. If it fails, the session stops and no comparison runs.
4. **Embedding and comparison:** 512-d ArcFace embeddings, cosine similarity, threshold calibrated per document type.
5. **Output:** similarity score, liveness score and a confidence band (match / review / mismatch), shown to the officer as separate signals.

## Backend integration

All face operations sit behind one interface. Only one implementation ships, and it is local.

```python
# backend/face_engine.py  (target design)
import numpy as np
from insightface.app import FaceAnalysis

class FaceEngine:
    def __init__(self, model_root: str):
        # model_root points to a pre-provisioned, checksum-verified local folder;
        # nothing is downloaded at runtime
        self.app = FaceAnalysis(name="buffalo_l", root=model_root,
                                providers=["CUDAExecutionProvider", "CPUExecutionProvider"])
        self.app.prepare(ctx_id=0, det_size=(640, 640))

    def embed(self, img_bgr):
        faces = self.app.get(img_bgr)
        if not faces:
            return None
        f = max(faces, key=lambda x: (x.bbox-x.bbox) * (x.bbox-x.bbox))
        return f.normed_embedding, float(f.det_score)

    def compare(self, doc_img, live_img):
        a, b = self.embed(doc_img), self.embed(live_img)
        if a is None or b is None:
            return {"status": "no_face"}
        return {"status": "ok", "similarity": float(np.dot(a, b))}
```

Liveness is a separate call that must pass before `compare` runs.

## Models and licensing

| Component | Model | Runtime | Licence note |
|---|---|---|---|
| Detector | SCRFD (InsightFace) | ONNX Runtime | InsightFace code is MIT |
| Recognizer | ArcFace R50 (`buffalo_l`) | ONNX Runtime | Models trained on InsightFace's data are non-commercial research only; commercial use of `buffalo_l` requires a separate licence from InsightFace |
| Liveness | InsightFace RGB liveness addon, or MiniFASNet | ONNX Runtime / PyTorch | Check the licence of the specific weights used |

Production path: obtain a commercial licence for the weights, or retrain the recognizer on data we are permitted to use with the MIT-licensed training code.

## Sovereignty controls (target design)

- No cloud implementation of `FaceEngine` is shipped, and the `boto3` dependency is removed.
- Model files are downloaded once during provisioning, pinned by SHA-256, and loaded from a fixed local path.
- Inference containers run on an internal network with default-deny egress, so a call to `rekognition.amazonaws.com` fails at the network level.
- Media and embeddings are encrypted at rest with keys held on our own servers, with the same retention and deletion rules as images.
- Every access to biometric data is audit-logged. Frames and embeddings never appear in application logs.

## Known limits

Passive RGB liveness is weaker than depth or infrared sensing. Deployment should use a depth-capable camera or a challenge-response step. We report FAR/FRR at a fixed threshold on our own document-versus-live pairs, not published LFW numbers.

## Credits

Face detection, alignment and recognition build on [InsightFace](https://github.com/deepinsight/insightface) (SCRFD, ArcFace, RetinaFace) by Jia Guo, Jiankang Deng and contributors. Please cite their papers where used.

# Cross Session Identity Intelligence | KEY INNOVATION
<img width="1153" height="756" alt="Screenshot 2026-09-30 132447" src="https://github.com/user-attachments/assets/93571c14-f094-46aa-996d-c881b272e098" />




# GEOPOL | KEY INNOVATION 

<img width="1229" height="906" alt="Screenshot 2026-09-30 115704" src="https://github.com/user-attachments/assets/9d15af2e-1511-4c28-af6c-af956002538e" />

Geopol is implemented as a React/Vite page using MapLibre GL for the interactive map. It loads synthetic checkpoint and movement data from `geopolDemoData.js`, converts that data into GeoJSON `FeatureCollection`s, and renders it as MapLibre layers: raster OpenStreetMap tiles, checkpoint circle layers, symbol labels, heatmap layers, and LineString movement trails. React state controls the selected checkpoint, metric, heatmap visibility, and movement search, while CSS styles the side panels and controls.


Geopol extends TALON from single-checkpoint verification into spatial and temporal movement analysis. It renders an all-India map of registered checkpoints with per-checkpoint analytics, overlays a session and anomaly-weighted heatmap for resource planning, and reconstructs individual movement trails as directed polylines across every checkpoint an identity has passed through. This makes anomalies visible that Verification Logs structurally cannot surface: impossible travel renders as a red dashed arc between two physically unreachable checkpoints, identity hopping appears as fragmented trails from one face hash under multiple names, and behavioural deviation is flagged when a new route falls outside an identity's historical footprint. Verification Logs are transaction-level; Geopol is pattern-level — the difference between checking a document and understanding a journey.



<img width="1024" height="225" alt="image" src="https://github.com/user-attachments/assets/f6832e21-9198-4705-acbc-0818c8c2bb61" />
<img width="1579" height="596" alt="Gemini_Generated_Image_y96uuwy96uuwy96u" src="https://github.com/user-attachments/assets/979c8d27-987c-4d66-a8d4-8da06abe7627" />



# Sarvam 105B Reasoning Layer Airtight Architecture and proposal

Status. In the prototype, the chat endpoint calls Sarvam's hosted API with synthetic data only. The production design below runs the model on government-controlled hardware with zero external calls. Sarvam has open-sourced its 30B and 105B models. The 105B is a Mixture-of-Experts model with about 10.3B active parameters, published under Apache 2.0 on Hugging Face. So the "local deployment depends on the licence" caveat in your current table is outdated, and you can replace it with the licence name.

Role. The model explains evidence and never decides. It has no database credentials, no object-store access, and no tools that write anything.

## Architecture (three zones):

Application zone. FastAPI backend, MySQL and MinIO. Only the backend can read case data.

Inference zone. A separate host runs vLLM or SGLang with Sarvam-105B and a local embedding model. It sits on an internal: true network with default-deny egress. The only allowed inbound connection is the backend, over mTLS.

Officer zone. Browsers reach only the backend over TLS. They never reach the inference host.

## Request flow:

• The officer asks a question about a case.

• The backend checks the officer's role and that case's access rights.

• The backend retrieves only the authorised records from MySQL and from a local vector index (FAISS or pgvector). Embeddings come from a local multilingual model such as bge-m3.

• The backend builds an evidence packet. It uses opaque record IDs, redacts what the question doesn't need (full Aadhaar numbers, raw biometrics, images and embeddings are never included), and states the question.

• The model returns a structured response: summary, risk reasons, uncertainty, and the record IDs it cited.

• The backend validates the output. Any cited ID not in the packet is rejected, and the response is labelled advisory.

• The audit ledger stores the prompt metadata, retrieved record IDs, model version and a response reference.

## Why this is airtight, as enforced controls:

• No egress. The inference host cannot resolve or reach external addresses, so even compromised model-serving code cannot exfiltrate anything.

• Offline weights. Download once during provisioning, pin by SHA-256, and run with HF_HUB_OFFLINE=1 and TRANSFORMERS_OFFLINE=1. Disable usage telemetry too (VLLM_NO_USAGE_STATS=1, DO_NOT_TRACK=1).

.

| Capability | TALON use |
|---|---|
| Long-context reasoning | Summarize multi-signal verification sessions and investigation trails |
| Structured responses | Return case summary, risk reasons, uncertainty, and recommended next steps |
| Local/private deployment target | Keep prompts and evidence inside an approved deployment boundary when supported by the selected Sarvam licence |
| Guarded retrieval | Backend retrieves only authorized case evidence before calling the model |
| Audit logging | Store prompt metadata, retrieved record IDs, model version, and response reference |

## Model benchmarks
<img width="997" height="663" alt="image" src="https://github.com/user-attachments/assets/e1b901c8-8b83-4a7a-9506-c5a69ac420a9" />


# INTEGRATIONS
<img width="1750" height="644" alt="Screenshot 2026-09-30 115852" src="https://github.com/user-attachments/assets/0e54f592-6bb0-4a9f-8b48-2162971e7d56" />
The Integrations module is a ready frontend interface for connecting TALON with trusted external verification APIs such as DigiLocker, UIDAI, Airports Authority systems, NATGRID, and passport authority records. It is currently implemented as a React/Vite integration registry with cards, connection toggles, search, filtering, role-based access, and detail modals.

In production, these cards would connect to backend FastAPI adapters that manage API credentials, consent flows, audit logging, and secure requests to approved sources. This helps TALON cross-check uploaded document data against issuer-verified records, airport/checkpoint movement signals, Aadhaar identity attributes, and intelligence alerts, improving safety by adding trusted-source verification beyond OCR, face match, and local document analysis.


TALON implements a hash-chained audit ledger for all screening events, officer actions, and system decisions. Each event is linked to its predecessor via SHA-256, so any edit, deletion, or reordering invalidates all subsequent hashes. This is intentionally not described as a blockchain — it is a practical tamper-evident ledger.

The ledger is written only by the backend under append-only permissions, signed per event with CRYSTALS-Dilithium, and periodically anchored to an external RFC 3161 timestamp authority. This gives TALON a mathematically provable audit trail — a property absent from current Indian border screening systems.

## Data Model and Database schema 
<img width="998" height="506" alt="image" src="https://github.com/user-attachments/assets/4b9fee21-7225-4df2-944f-6c2c39112c24" />


# Security Strategy 


TALON is designed with a **security-first architecture** because it handles highly sensitive identity, biometric, travel, and document-verification data.

### Implemented Security Measures

- **Backend Authentication & Secure Sessions**
  - Salted password hashing.
  - Server-managed session tokens.
  - Session expiry and logout revocation.
  - HttpOnly cookies.
  - CSRF protection for authenticated requests.

- **Role-Based Permission Checks**
  - Backend authorization for sensitive operations.
  - Controlled access to case evaluation, officer decisions, audit verification, and integration endpoints.

- **Server-Controlled Decision Logic**
  - Critical verification thresholds are enforced by the backend.
  - Prevents the frontend from directly controlling important verification decisions.

- **Secure Upload Validation**
  - File-signature and extension validation.
  - Image and PDF structure checks.
  - File-size, page-count, and image-dimension limits.
  - Rejection of malformed or unsupported documents.

- **Reduced Sensitive Browser Storage**
  - Raw document images and face captures are minimized in browser persistence.
  - Only necessary workflow metadata is retained where possible.

- **Tamper-Evident Audit Trail**
  - Security-sensitive events are stored in a **SHA-256 hash-chained audit ledger**.
  - Each event is linked to the previous event, helping detect unauthorized modification of audit history.

- **Authenticated Evidence Manifests**
  - HMAC-SHA-256 protects integrity information associated with verification evidence, policy versions, and processing results.

- **Human-in-the-Loop Verification**
  - Uncertain, incomplete, or suspicious cases can be escalated for manual review.
  - AI-generated results are treated as decision-support signals rather than unquestionable final decisions.

---

### Proposed Production Security

- **End-to-End Encryption**
  - TLS-secured network communication.
  - Encryption at rest for databases, documents, biometric evidence, and backups.
  - KMS-managed encryption keys.

- **Private / Government-Controlled Deployment**
  - Private VPC architecture.
  - Government-approved cloud infrastructure.
  - Isolated environments for sensitive AI and document-processing workloads.

- **IAM & Least-Privilege Access**
  - Officers, administrators, backend services, AI models, and external integrations receive only the minimum permissions required.

- **Secure Secrets Management**
  - API keys, database passwords, signing keys, and integration credentials stored using dedicated secret-management systems.

- **Security Monitoring**
  - Centralized audit logging.
  - Access monitoring.
  - Intrusion and anomaly detection.
  - Periodic security review and revalidation.

---

### Blockchain / Distributed Audit Layer

TALON currently implements a **tamper-evident hash-chained audit ledger** rather than a full blockchain.

For production deployment, this can be extended using a **permissioned blockchain or externally anchored distributed audit system**.

The proposed blockchain layer can store:

- Cryptographic event hashes.
- Verification-result hashes.
- Officer decision hashes.
- Timestamps.
- Case references.
- Audit proofs.

Raw sensitive data such as:

- Passport images.
- Aadhaar information.
- Face images.
- Biometric evidence.

would **not be directly stored on the blockchain**.

Instead, this information would remain inside secure government-controlled storage, while blockchain records would act as independent proofs of integrity and event history.

This can provide:

- Stronger audit traceability.
- Better detection of historical record manipulation.
- Cross-agency verification of audit records.
- Improved accountability.
- Independent verification of important TALON actions.

---

### Defence-in-Depth Security Model

TALON follows a **defence-in-depth security approach**, combining:

- Authentication.
- Authorization.
- Encryption.
- Secure storage.
- Upload validation.
- Audit integrity.
- Blockchain-based integrity proofs.
- AI confidence thresholds.
- Controlled government integrations.
- Human review.

The objective is to ensure that **no single AI model, verification signal, user account, or security mechanism becomes the sole point of trust in the system**.
## Deployment and Security Direction

For local development, TALON runs as a Vite frontend and FastAPI backend. For a serious pilot, the system should be deployed with isolated services, encrypted storage, backend-only secrets, and observability.

| Area | Recommended production approach |
|---|---|
| Frontend hosting | Static build behind HTTPS and authenticated access |
| Backend | Dockerized FastAPI service behind an internal load balancer |
| Object storage | AWS S3, self-hosted MinIO, or NIC MeghRaj-compatible storage with encryption and object hashing |
| Database | MySQL 8/PostgreSQL with encrypted sensitive fields and append-only audit writes |
| Secrets | AWS Secrets Manager, Parameter Store, or equivalent government-approved secret store |
| Face comparison | AWS Rekognition or approved biometric service called only from backend |
| Network | Private subnets, no public database, tight security groups, VPC endpoints where available |
| Monitoring | CloudWatch or Prometheus/Grafana for service health, latency, errors, and model availability |
| AWS activity audit | CloudTrail for AWS API activity |
| Application audit | TALON hash-chained audit ledger for officer actions and session events |
| Retention | Fixed retention periods, legal hold support, verified deletion jobs |

### Database 
## Overview

TALON includes a versioned MySQL 8.0 database package for storing screening cases, organizations, checkpoints, users, documents, live captures, OCR/MRZ results, validation and forensic findings, biometric checks, risk assessments, officer decisions, audit events, retention policies, legal holds, and verified purge records. The schema contains 30 core tables and is applied through ordered SQL migrations, with an additional authentication migration for user email, password-hash, and account-policy fields. The database is designed as an officer-assist system of record; it stores verification evidence and decisions but does not perform OCR, AI inference, biometric matching, or final border decisions itself.

## Database Design

`screening_cases` acts as the central entity. Each case can contain multiple documents, document files, live-media captures, and versioned analysis runs. OCR, MRZ, validation, forensic, and biometric outputs are linked to their source evidence and contribute to explainable risk assessments. Officer actions are stored separately in `workflow_decisions`, ensuring that AI-generated recommendations remain advisory. MySQL foreign keys, indexes, `CHECK` constraints, UTC timestamps, binary UUIDs, encrypted identity fields, HMAC lookup tokens, content hashes, audit-chain fields, retention rules, legal holds, access tokens, and verified purge records provide traceability and lifecycle control. The migration package and ER diagrams were validated against MySQL 8.0.45 using synthetic demonstration data only.

## Database Tradeoff

The design uses MySQL for structured metadata, relationships, integrity checks, audit records, and workflow decisions, while large immutable files such as passport images, PDFs, crops, and live captures are intended for encrypted self-hosted MinIO storage. This avoids storing large binary objects in relational tables and allows independent object lifecycle and retention management, but requires backend integration for upload quarantine, malware scanning, object hashing, authorization, retention, and deletion verification. The package intentionally avoids an external database service, vector database, and blockchain in V1 to reduce complexity and maintain deployment control; the current application still requires backend integration before this MySQL package becomes the active production data store.

## Repository Structure

```text
mainapp/
  backend/      FastAPI service, OCR, model inference, Rekognition, CSII service
  frontend/     React/Vite officer interface, dashboard, upload flow, CSII, Geopol
  models/       Aadhaar and passport model notebooks
  database/     MySQL schema package and database design documentation
  docs/         Demo and architecture notes
```

## Local Development

Backend:

```powershell
cd backend
python main.py
```

Frontend:

```powershell
cd frontend
npm install
npm run dev
```

The frontend expects:

```env
VITE_API_URL=http://localhost:8000
VITE_API_TOKEN=veriquickx-secret-token-change-in-production
```

The backend expects matching `API_TOKEN`, Poppler/Tesseract configuration for OCR, and optional AWS Rekognition credentials for face comparison.

## Current Limitations

| Area | Honest status |
|---|---|
| Government integrations | Planned only. UIDAI, passport authority, airport systems, NATGRID, and watchlists are not connected in this prototype. |
| CSII | Synthetic demo records only. No real Aadhaar, immigration, or intelligence system is queried. |
| Geopol | Demo checkpoint data and travel trails. Not connected to live passenger movement feeds. |
| Forensic tampering | UI and schema path exist, but a real detector is not connected to the active processing service yet. |
| Sarvam private deployment | Planned architecture. The final deployment model, licence, and isolation mode must be confirmed with the provider and authority. |
| Model metrics | Passport notebook metrics are available. Aadhaar metrics need a clean exported evaluation run before formal claims. |

## Demo Q&A Preparation

| Question | Strong answer |
|---|---|
| Is TALON making the final border decision? | No. TALON is officer decision support. It extracts evidence, highlights inconsistencies, and records decisions, but the authorized officer remains responsible. |
| Is CSII connected to real Aadhaar or NATGRID data? | Not in the prototype. The demo uses synthetic graph records. The architecture is ready for secure API integration only after legal and authority approval. |
| Is the audit ledger a blockchain? | No. It is a hash-chained audit ledger. It is cheaper, simpler, and honest: every event links to the previous event hash, making edits detectable. |
| Can AWS Rekognition return a face hash? | No. CompareFaces returns similarity and face bounding details, not a reusable biometric hash. TALON uses opaque evidence references instead of pretending to store face hashes. |
| What happens if one module fails? | TALON marks that module unavailable or not run. It does not silently count unavailable modules as pass. |
| Why use Sarvam 105B? | Sarvam 105B is positioned as a reasoning layer for Indian context and natural-language investigation. TALON uses it to explain authorized records, not to directly verify documents. |
| What is production-ready now? | The application demonstrates the workflow, dashboard, CSII/Geopol concepts, OCR/MRZ path, Rekognition integration path, and audit-chain concept. Full production requires backend database integration, real forensic model, deployment hardening, and authorized data-source integrations. |

## Project Identity

**Project:** TALON - Tampering and Anomaly Locator and Operational Net  
**Event:** Smart India Hackathon 2026  
**Problem Statement:** AI-Based Fake Identity and Document Screening System  
**Technology Bucket:** AI/ML, Cloud Computing, Cybersecurity, Graph Intelligence
