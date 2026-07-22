# System Architecture Diagram

```mermaid
flowchart TD
    A[Market Data Providers] --> B[Ingestion and Normalization]
    B --> C[Raw Market Data]
    C --> D[Curated Bars]
    D --> E[Feature Engineering and Validation]
    E --> F[ML Features]
    F --> G[Model Training and Evaluation]

    G --> G1[Chronological Holdout Testing]
    G --> G2[Walk-Forward Validation]
    G --> G3[Experiment Comparison and Ranking]
    G --> G4[Signal Generation and Safeguards]

    G4 --> H[FastAPI Service Layer]
    H --> I[Streamlit Dashboard]

    I --> J1[Guided Mode]
    I --> J2[Trader Mode]
    I --> J3[Quant Mode]

    J1 --> K1[Retail-Friendly Signal Experience]
    J2 --> K2[Pipeline Activity and Model Insight]
    J3 --> K3[Pipeline Operations Center]
    J3 --> K4[Feature Selection and Research Controls]

    L[Artifacts and Experiment Metadata]
    G --> L
    L --> H

    M[Private Source Repository] --> N[CI/CD Build Pipeline]
    N --> O[Private Amazon ECR]
    O --> P[Amazon ECS Demo Environment]
    H --> P
    P --> Q[Restricted Public Demo]
```
