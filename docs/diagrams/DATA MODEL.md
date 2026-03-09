```mermaid
erDiagram

STORE {
    int store_id
    string region
    float floor_area
}

SHELF {
    int shelf_id
    int store_id
    string aisle
}

PRODUCT {
    int product_id
    string category
    string brand
}

PLANOGRAM {
    int planogram_id
    int shelf_id
    int product_id
    int facings
}

SALES_TRANSACTION {
    int sale_id
    int store_id
    int product_id
    int quantity
    float revenue
}

INVENTORY_POSITION {
    int inventory_id
    int store_id
    int product_id
    int stock_level
}

STORE ||--o{ SHELF : contains
SHELF ||--o{ PLANOGRAM : displays
PRODUCT ||--o{ PLANOGRAM : appears_in
STORE ||--o{ SALES_TRANSACTION : records
PRODUCT ||--o{ SALES_TRANSACTION : sold_as
STORE ||--o{ INVENTORY_POSITION : holds
PRODUCT ||--o{ INVENTORY_POSITION : stocked_as
```