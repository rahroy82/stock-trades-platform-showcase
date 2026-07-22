# System Architecture Diagram

```mermaid
flowchart TD
    A[Market Data Providers] --> B[Ingestion and Normalization]
    B --> C[Cloud Data Lake]

    C --> C1[Raw Market Data]
    C --> C2[Curated Bars]
    C --> C3[ML Features]
    C --> C4[Artifacts and Experiment Metadata]

    C2 --> D[Feature Engineering and Validation]
    C3 --> E[Model Training and Evaluation]

    D --> E
    E --> E1[Chronological Holdout Testing]
    E --> E2[Walk-Forward Validation]
    E --> E3[Experiment Comparison and Ranking]
    E --> E4[Signal Generation and Safeguards]

    E4 --> F[FastAPI Service Layer]

    F --> G1[Guided Mode]
    F --> G2[Trader Mode]
    F --> G3[Quant Mode]

    G3 --> H[Pipeline Operations Center]
    G3 --> I[Feature Selection and Research Controls]
    G2 --> J[Pipeline Activity and Model Insight]
    G1 --> K[Retail-Friendly Signal Experience]

    L[Private Source Repository] --> M[CI/CD Build Pipeline]
    M --> N[Private Container Registry]
    N --> O[AWS Demo Deployment]
    O --> P[Restricted Public Demo]

    F --> O
```
