``` mermaid
graph LR

PhysicalStore --> Sensors
Sensors --> DataPlatform
DataPlatform --> DigitalTwinModel
DigitalTwinModel --> Simulation
Simulation --> Optimization
Optimization --> StoreOperations
```