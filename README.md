# Звіт з лабораторної роботи №4

## Загальна інформація
- ПІБ студента: Шавирін Ярослав Олексійович
- Група: ІПЗ-31
- Варіант (предметна область): База даних ресторану
- Рівень виконання: 1

## Опис предметної області

Ресторан об'єднує роботу залу (столики, бронювання, замовлення гостей, оплата), кухні та бару (рецептури/технологічні карти, приготування страв, списання інгредієнтів), складу (постачання, залишки, інвентаризація) та персоналу.

#### Основні бізнес-процеси

1) Бронювання та посадка гостей: резервування столиків на конкретний час, фіксація посадки та статусу столика (вільний, заброньований, зайнятий, потребує прибирання).
2) Прийом та виконання замовлень: створення замовлення офіціантом на столику або навынос, передача позицій на кухню/бар, відстеження статусів приготування та подачі.
3) Списання інгредієнтів і складський облік: приймання товарів від постачальників, автоматичне списання продуктів за технологічною карткою страви, облік залишків і списань/псування.
4) Розрахунок і закриття чека: підрахунок суми замовлення (з урахуванням знижок, сервісного збору чи податків), вибір способу оплати, закриття рахунку та звільнення столика.
5) Керування персоналом і змінами: робота офіціантів, кухарів, барменів і адміністраторів у межах змін.

#### Ключові зв'язки між об'єктами

1) Столик ↔ Бронювання: один до багатьох — один столик може мати багато бронювань у різні дати/години.
2) Столик ↔ Замовлення: один до багатьох — за столиком послідовно обслуговуються різні замовлення (або замовлення може бути без столика, якщо навинос/доставка).
3) Працівник ↔ Замовлення: один до багатьох — офіціант веде кілька замовлень.
4) Гість ↔ Бронювання / Замовлення: один до багатьох (опціонально) — постійний гість може мати історію бронювань і замовлень.
5) Страва/Напій ↔ Інгредієнти (через технологічну карту): багато до багатьох — одна страва містить кілька інгредієнтів у заданій нормі, а один інгредієнт використовується у багатьох стравах.
6) Замовлення ↔ Страви/Напої (через склад замовлення): багато до багатьох — одне замовлення включає кілька позицій меню з фіксацією кількості та ціни на момент замовлення.

## Концептуальна модель

- Зв'язок: DiningArea — RestaurantTable,  -- Тип: 1:N,  --- Кардинальність (Зліва ↔ Справа): (1,1) ↔ (0,N), ---- Пояснення бізнес-правила: Кожен столик належить одній зоні залу; нова зона може ще не мати столиків.

- Зв'язок: RestaurantTable — Reservation,  -- Тип: 1:N,  --- Кардинальність (Зліва ↔ Справа): (1,1) ↔ (0,N), ---- Пояснення бізнес-правила: Бронювання закріплюється за конкретним столиком; столик може не мати бронювань.

- Зв'язок: Guest — Reservation,  -- Тип: M:N (через StockBalance),  --- Кардинальність (Зліва ↔ Справа): (0,1) ↔ (0,N), ---- Пояснення бізнес-правила: Бронювання може бути прив'язане до профілю гостя або оформлене без реєстрації.

- Зв'язок: RestaurantTable — Order,  -- Тип: 1:N,  --- Кардинальність (Зліва ↔ Справа): (0,1) ↔ (0,N), ---- Пояснення бізнес-правила: Замовлення може бути прив'язане до столика

![alt text](4/image-90.png)

## Логічна схема

Реляційна схема таблиць та обмеження цілісності
1. dining_areas (Зони залу)
PK: area_id (INT, AUTO_INCREMENT)

Обмеження:

name (VARCHAR(100)) — NOT NULL, UNIQUE
description (VARCHAR(255)) — NULL
is_active (BOOLEAN) — NOT NULL, DEFAULT TRUE

2. restaurant_tables (Столики)
PK: table_id (INT, AUTO_INCREMENT)

FK: area_id (INT) — NOT NULL, REFERENCES dining_areas(area_id) ON DELETE RESTRICT

Обмеження:

table_number (VARCHAR(20)) — NOT NULL, UNIQUE
seats (INT) — NOT NULL, CHECK (seats > 0)
status (VARCHAR(20)) — NOT NULL, DEFAULT 'available', CHECK (status IN ('available', 'reserved', 'occupied', 'cleaning'))

3. guests (Гості)
PK: guest_id (INT, AUTO_INCREMENT)

Обмеження:

full_name (VARCHAR(150)) — NOT NULL
phone (VARCHAR(20)) — NOT NULL, UNIQUE
email (VARCHAR(100)) — NULL, UNIQUE
bonus_points (INT) — NOT NULL, DEFAULT 0, CHECK (bonus_points >= 0)

4. reservations (Бронювання)
PK: reservation_id (INT, AUTO_INCREMENT)

FK:

table_id (INT) — NOT NULL, REFERENCES restaurant_tables(table_id) ON DELETE RESTRICT
guest_id (INT) — NULL, REFERENCES guests(guest_id) ON DELETE SET NULL

Обмеження:

reserved_from (TIMESTAMP) — NOT NULL
reserved_to (TIMESTAMP) — NOT NULL, CHECK (reserved_to > reserved_from)
party_size (INT) — NOT NULL, CHECK (party_size > 0)
status (VARCHAR(20)) — NOT NULL, DEFAULT 'booked', CHECK (status IN ('booked', 'seated', 'completed', 'cancelled', 'no_show'))

5. staff_members (Працівники)
PK: staff_id (INT, AUTO_INCREMENT)

Обмеження:

full_name (VARCHAR(150)) — NOT NULL
role (VARCHAR(30)) — NOT NULL, CHECK (role IN ('waiter', 'chef', 'bartender', 'host', 'manager', 'admin'))
phone (VARCHAR(20)) — NOT NULL, UNIQUE
hire_date (DATE) — NOT NULL
is_active (BOOLEAN) — NOT NULL, DEFAULT TRUE

6. ingredients (Інгредієнти / Склад)
PK: ingredient_id (INT, AUTO_INCREMENT)

Обмеження:

sku (VARCHAR(50)) — NOT NULL, UNIQUE
name (VARCHAR(150)) — NOT NULL
category (VARCHAR(40)) — NOT NULL, CHECK (category IN ('meat', 'seafood', 'dairy', 'produce', 'dry_goods', 'beverages', 'packaging'))
unit (VARCHAR(15)) — NOT NULL, CHECK (unit IN ('g', 'kg', 'ml', 'l', 'pcs'))
min_stock (DECIMAL(10,3)) — NOT NULL, DEFAULT 0, CHECK (min_stock >= 0)
current_stock (DECIMAL(10,3)) — NOT NULL, DEFAULT 0, CHECK (current_stock >= 0)

7. suppliers (Постачальники)
PK: supplier_id (INT, AUTO_INCREMENT)

Обмеження:

company_name (VARCHAR(150)) — NOT NULL, UNIQUE
contact_person (VARCHAR(100)) — NOT NULL
phone (VARCHAR(20)) — NOT NULL
email (VARCHAR(100)) — NULL, UNIQUE

8. supply_deliveries (Поставки на склад)
PK: delivery_id (INT, AUTO_INCREMENT)

FK: supplier_id (INT) — NOT NULL, REFERENCES suppliers(supplier_id) ON DELETE RESTRICT

Обмеження:

invoice_number (VARCHAR(50)) — NOT NULL, UNIQUE
delivered_at (TIMESTAMP) — NOT NULL, DEFAULT CURRENT_TIMESTAMP
total_cost (DECIMAL(10,2)) — NOT NULL, CHECK (total_cost >= 0)

9. menu_items (Позиції меню)
PK: menu_item_id (INT, AUTO_INCREMENT)

Обмеження:

name (VARCHAR(150)) — NOT NULL, UNIQUE
category (VARCHAR(40)) — NOT NULL, CHECK (category IN ('appetizer', 'main_course', 'soup', 'dessert', 'beverage', 'alcohol'))
price (DECIMAL(10,2)) — NOT NULL, CHECK (price >= 0)
is_available (BOOLEAN) — NOT NULL, DEFAULT TRUE

10. recipe_ingredients (Технологічні карти — зв'язок M:N)
PK: recipe_id (INT, AUTO_INCREMENT)

FK:

menu_item_id (INT) — NOT NULL, REFERENCES menu_items(menu_item_id) ON DELETE CASCADE
ingredient_id (INT) — NOT NULL, REFERENCES ingredients(ingredient_id) ON DELETE RESTRICT

Обмеження:

quantity_required (DECIMAL(10,3)) — NOT NULL, CHECK (quantity_required > 0)
UNIQUE (menu_item_id, ingredient_id)

11. orders (Замовлення / Чеки)
PK: order_id (INT, AUTO_INCREMENT)

FK:

table_id (INT) — NULL, REFERENCES restaurant_tables(table_id) ON DELETE SET NULL
staff_id (INT) — NOT NULL, REFERENCES staff_members(staff_id) ON DELETE RESTRICT
guest_id (INT) — NULL, REFERENCES guests(guest_id) ON DELETE SET NULL

Обмеження:

receipt_number (VARCHAR(30)) — NOT NULL, UNIQUE
opened_at (TIMESTAMP) — NOT NULL, DEFAULT CURRENT_TIMESTAMP
closed_at (TIMESTAMP) — NULL, CHECK (closed_at IS NULL OR closed_at >= opened_at)
total_amount (DECIMAL(10,2)) — NOT NULL, DEFAULT 0.00, CHECK (total_amount >= 0)
payment_method (VARCHAR(20)) — NULL, CHECK (payment_method IS NULL OR payment_method IN ('cash', 'card', 'nfc', 'mixed'))
status (VARCHAR(20)) — NOT NULL, DEFAULT 'open', CHECK (status IN ('open', 'sent_to_kitchen', 'paid', 'cancelled'))

12. order_items (Склад замовлення — зв'язок M:N)
PK: order_item_id (INT, AUTO_INCREMENT)

FK:

order_id (INT) — NOT NULL, REFERENCES orders(order_id) ON DELETE CASCADE
menu_item_id (INT) — NOT NULL, REFERENCES menu_items(menu_item_id) ON DELETE RESTRICT

Обмеження:

quantity (INT) — NOT NULL, CHECK (quantity > 0)
unit_price (DECIMAL(10,2)) — NOT NULL, CHECK (unit_price >= 0)
kitchen_status (VARCHAR(20)) — NOT NULL, DEFAULT 'pending', CHECK (kitchen_status IN ('pending', 'preparing', 'ready', 'served', 'cancelled'))
UNIQUE (order_id, menu_item_id)


## Реалізація в PostgreSQL
[Основні SQL-скрипти створення таблиць]

```sql
-- 1. Зали ресторану
CREATE TABLE halls (
    hall_id SERIAL PRIMARY KEY,
    hall_name VARCHAR(100) NOT NULL,
    capacity INT NOT NULL,
    CONSTRAINT uq_halls_name UNIQUE (hall_name),
    CONSTRAINT chk_halls_capacity CHECK (capacity > 0)
);
```
```sql
-- 2. Столики
CREATE TABLE table_spots (
    table_id SERIAL PRIMARY KEY,
    hall_id INT NOT NULL,
    table_code VARCHAR(20) NOT NULL,
    seats_count INT NOT NULL,
    state VARCHAR(20) NOT NULL DEFAULT 'free',
    CONSTRAINT uq_table_spots_code UNIQUE (table_code),
    CONSTRAINT chk_table_spots_seats CHECK (seats_count > 0),
    CONSTRAINT chk_table_spots_state CHECK (state IN ('free', 'reserved', 'busy', 'cleaning')),
    CONSTRAINT fk_table_spots_hall FOREIGN KEY (hall_id)
        REFERENCES halls (hall_id)
        ON DELETE RESTRICT
);
```

```sql
-- 3. Офіціанти
CREATE TABLE waiters (
    waiter_id SERIAL PRIMARY KEY,
    full_name VARCHAR(150) NOT NULL,
    phone VARCHAR(20) NOT NULL,
    active BOOLEAN NOT NULL DEFAULT TRUE,
    CONSTRAINT uq_waiters_phone UNIQUE (phone)
);
```

```sql
-- 4. Позиції меню
CREATE TABLE menu_items (
    item_id SERIAL PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    dish_type VARCHAR(20) NOT NULL,
    unit_price NUMERIC(10, 2) NOT NULL,
    available BOOLEAN NOT NULL DEFAULT TRUE,
    CONSTRAINT uq_menu_items_title UNIQUE (title),
    CONSTRAINT chk_menu_items_type CHECK (dish_type IN ('starter', 'main', 'soup', 'dessert', 'drink')),
    CONSTRAINT chk_menu_items_price CHECK (unit_price >= 0)
);
```

```sql
-- 5. Інгредієнти
CREATE TABLE ingredients (
    ingredient_id SERIAL PRIMARY KEY,
    code VARCHAR(40) NOT NULL,
    name VARCHAR(150) NOT NULL,
    measure_unit VARCHAR(10) NOT NULL,
    stock_qty NUMERIC(10, 3) NOT NULL DEFAULT 0,
    min_qty NUMERIC(10, 3) NOT NULL DEFAULT 0,
    CONSTRAINT uq_ingredients_code UNIQUE (code),
    CONSTRAINT chk_ingredients_unit CHECK (measure_unit IN ('g', 'kg', 'ml', 'l', 'pcs')),
    CONSTRAINT chk_ingredients_stock CHECK (stock_qty >= 0),
    CONSTRAINT chk_ingredients_min CHECK (min_qty >= 0)
);
```

```sql
-- 6. Технологічні карти (зв'язок M:N між menu_items та ingredients)
CREATE TABLE recipe_lines (
    recipe_line_id SERIAL PRIMARY KEY,
    item_id INT NOT NULL,
    ingredient_id INT NOT NULL,
    needed_qty NUMERIC(10, 3) NOT NULL,
    CONSTRAINT chk_recipe_lines_qty CHECK (needed_qty > 0),
    CONSTRAINT uq_recipe_lines_pair UNIQUE (item_id, ingredient_id),
    CONSTRAINT fk_recipe_lines_item FOREIGN KEY (item_id)
        REFERENCES menu_items (item_id)
        ON DELETE CASCADE,
    CONSTRAINT fk_recipe_lines_ingredient FOREIGN KEY (ingredient_id)
        REFERENCES ingredients (ingredient_id)
        ON DELETE RESTRICT
);
```

```sql
-- 7. Замовлення
CREATE TABLE customer_orders (
    order_id SERIAL PRIMARY KEY,
    bill_number VARCHAR(30) NOT NULL,
    table_id INT,
    waiter_id INT NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    total_sum NUMERIC(10, 2) NOT NULL DEFAULT 0.00,
    pay_type VARCHAR(10),
    order_status VARCHAR(20) NOT NULL DEFAULT 'open',
    CONSTRAINT uq_customer_orders_bill UNIQUE (bill_number),
    CONSTRAINT chk_customer_orders_sum CHECK (total_sum >= 0),
    CONSTRAINT chk_customer_orders_pay CHECK (pay_type IS NULL OR pay_type IN ('cash', 'card', 'qr')),
    CONSTRAINT chk_customer_orders_status CHECK (order_status IN ('open', 'cooking', 'paid', 'cancelled')),
    CONSTRAINT fk_customer_orders_table FOREIGN KEY (table_id)
        REFERENCES table_spots (table_id)
        ON DELETE SET NULL,
    CONSTRAINT fk_customer_orders_waiter FOREIGN KEY (waiter_id)
        REFERENCES waiters (waiter_id)
        ON DELETE RESTRICT
);
```

```sql
-- 8. Позиції замовлення (зв'язок M:N між customer_orders та menu_items)
CREATE TABLE order_lines (
    order_line_id SERIAL PRIMARY KEY,
    order_id INT NOT NULL,
    item_id INT NOT NULL,
    portion_qty INT NOT NULL,
    sold_price NUMERIC(10, 2) NOT NULL,
    CONSTRAINT chk_order_lines_qty CHECK (portion_qty > 0),
    CONSTRAINT chk_order_lines_price CHECK (sold_price >= 0),
    CONSTRAINT uq_order_lines_pair UNIQUE (order_id, item_id),
    CONSTRAINT fk_order_lines_order FOREIGN KEY (order_id)
        REFERENCES customer_orders (order_id)
        ON DELETE CASCADE,
    CONSTRAINT fk_order_lines_item FOREIGN KEY (item_id)
        REFERENCES menu_items (item_id)
        ON DELETE RESTRICT
);
```

## Висновки
### Що було реалізовано
1) Проаналізовано предметну область «База даних ресторану» (бізнес-процеси залу, замовлень, рецептур і складу).

2) Побудовано ER-діаграму з 8 сутностей і реляційну схему в 3НФ із розкритими зв'язками M:N та збереженням історичної ціни позиції у чеку.

3) Реалізовано фізичну схему в PostgreSQL (halls, table_spots, waiters, menu_items, ingredients, recipe_lines, customer_orders, order_lines) з типами даних, обмеженнями (PK, FK, UNIQUE, NOT NULL, CHECK) і правилами видалення.

4) Підготовлено тестові дані, SQL-запити та консольний Python-застосунок для CRUD.

### Здобуті навички
1) Проєктування ER-моделей і нормалізація реляційних схем до 3НФ.

2) Визначення ключів, зв'язків та обмежень цілісності в PostgreSQL.

3) Практична робота в psql у терміналі Windows та діагностика типових помилок вводу й шляхів.
