                           ┌─────────────────────────┐
                           │          USERS          │
                           ├─────────────────────────┤
                           │ PK id                   │
                           │ full_name               │
                           │ email                   │
                           │ password_hash           │
                           │ role                    │
                           │ is_active               │
                           │ created_at              │
                           └───────────┬─────────────┘
                                       │
                    ┌──────────────────┼──────────────────┐
                    │                  │                  │
                    │                  │                  │
                    ▼                  ▼                  ▼
          ┌─────────────────┐  ┌──────────────┐   ┌──────────────────┐
          │     VENDORS     │  │    ORDERS    │   │  NOTIFICATIONS   │
          ├─────────────────┤  ├──────────────┤   ├──────────────────┤
          │ PK id           │  │ PK id        │   │ PK id            │
          │ FK user_id      │  │ FK user_id   │   │ FK user_id       │
          │ business_name   │  │ FK stall_id  │   │ FK order_id      │
          │ status          │  │ order_code   │   │ notification_type│
          └────────┬────────┘  │ status       │   │ message          │
                   │           │ pickup_token │   │ delivery_status  │
                   │           │ total_amount │   └──────────────────┘
                   ▼           └───────┬──────┘
          ┌─────────────────┐          │
          │     STALLS      │          │
          ├─────────────────┤          │
          │ PK id           │          ├───────────────┐
          │ FK vendor_id    │          │               │
          │ name            │          ▼               ▼
          │ location        │   ┌──────────────┐ ┌───────────────┐
          │ category        │   │ ORDER_ITEMS  │ │   PAYMENTS    │
          │ opening_time    │   ├──────────────┤ ├───────────────┤
          │ closing_time    │   │ PK id        │ │ PK id         │
          │ status          │   │ FK order_id  │ │ FK order_id   │
          └────────┬────────┘   │ FK menu_item │ │ payment_method│
                   │            │ quantity     │ │ transaction_ref│
                   │            │ unit_price   │ │ amount        │
                   ▼            │ line_total   │ │ status        │
          ┌─────────────────┐   └──────┬───────┘ │ failure_reason│
          │   MENU_ITEMS    │          │         └───────────────┘
          ├─────────────────┤          │
          │ PK id           │◄─────────┘
          │ FK stall_id     │
          │ FK category_id  │
          │ name            │
          │ description     │
          │ price           │
          │ prep_time       │
          │ is_available    │
          └────────┬────────┘
                   │
                   ▼
          ┌─────────────────┐
          │ MENU_CATEGORIES │
          ├─────────────────┤
          │ PK id           │
          │ name            │
          │ is_active       │
          └─────────────────┘


          ┌─────────────────────────┐
          │    SYSTEM_SETTINGS      │
          ├─────────────────────────┤
          │ PK id                   │
          │ setting_key             │
          │ setting_value           │
          │ description             │
          │ updated_at              │
          └─────────────────────────┘