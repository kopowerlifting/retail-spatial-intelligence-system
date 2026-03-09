```mermaid
flowchart LR

subgraph Source Systems
A[AutoCAD Store Layouts]
B[Spaceman Planograms]
C[POS Transactions]
D[Inventory System]
E[Supplier Deliveries]
end

subgraph Ingestion Layer
F[Lakeflow / ETL Pipelines]
end

subgraph Data Platform
G[Databricks Lakehouse]
end

subgraph Transformation Layer
H[Feature Engineering]
I[Data Models]
end

subgraph Ontology Layer
J[Store Object]
K[Shelf Object]
L[Product Object]
M[Inventory Position]
N[Sales Event]
end

subgraph Applications
O[Operational Dashboard]
P[Shelf Optimization Tool]
Q[Demand Prediction Model]
end

A --> F
B --> F
C --> F
D --> F
E --> F

F --> G
G --> H
H --> I

I --> J
I --> K
I --> L
I --> M
I --> N

J --> O
K --> O
L --> P
M --> P
N --> Q
```