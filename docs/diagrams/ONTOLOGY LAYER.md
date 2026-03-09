``` mermaid
graph TD

Store -->|contains| Shelf
Shelf -->|displays| Product
Product -->|sold_in| SalesEvent
Product -->|stocked_as| InventoryPosition
Store -->|executes| Planogram
Planogram -->|places| Product
InventoryPosition -->|replenished_by| SupplierDelivery
SalesEvent -->|occurs_at| Store
```