# Лабораторна робота 1. Робота з СУБД PostgreSQL та основи SQL

## Загальна інформація

**Здобувач освіти:** Морозюк Микола Вікторович  
**Група:** ІПЗ-32  
**Обраний рівень складності:** 2

## Виконання завдань


### Підготовка: структура бази даних

#### 1. Список таблиць

```sql
SELECT table_name FROM information_schema.tables WHERE table_schema = 'public' ORDER BY table_name;
```

Пояснення: У базі створено 8 таблиць після імпорту technomart.sql.

![Результат запиту 1](q01.png)

#### 2. Структура таблиці customers

```sql
SELECT column_name, data_type, is_nullable FROM information_schema.columns WHERE table_name = 'customers' ORDER BY ordinal_position;
```

![Результат запиту 2](q02.png)


### Рівень 1

#### 3. Усі записи з customers

```sql
SELECT * FROM customers;
```

![Результат запиту 3](q03.png)

#### 4. Назви товарів і ціни

```sql
SELECT product_name, unit_price FROM products;
```

![Результат запиту 4](q04.png)

#### 5. Контакти співробітників

```sql
SELECT first_name, last_name, phone, email FROM employees;
```

![Результат запиту 5](q05.png)

#### 6. Клієнти з Києва

```sql
SELECT * FROM customers WHERE city = 'Київ';
```

![Результат запиту 6](q06.png)

#### 7. Товари дорожчі за 25000 грн

```sql
SELECT product_name, unit_price FROM products WHERE unit_price > 25000;
```

![Результат запиту 7](q07.png)

#### 8. Замовлення зі статусом delivered

```sql
SELECT order_id, customer_id, order_date, order_status FROM orders WHERE order_status = 'delivered';
```

![Результат запиту 8](q08.png)

#### 9. Співробітники відділу продажів

```sql
SELECT first_name, last_name, title FROM employees WHERE title ILIKE '%продаж%';
```

![Результат запиту 9](q09.png)

#### 10. Товари за зростанням ціни

```sql
SELECT product_name, unit_price FROM products ORDER BY unit_price ASC;
```

![Результат запиту 10](q10.png)

#### 11. Клієнти за алфавітом

```sql
SELECT contact_name, city FROM customers ORDER BY contact_name;
```

![Результат запиту 11](q11.png)

#### 12. Замовлення від найновіших

```sql
SELECT order_id, order_date, order_status FROM orders ORDER BY order_date DESC;
```

![Результат запиту 12](q12.png)

#### 13. 10 найдорожчих товарів

```sql
SELECT product_name, unit_price FROM products ORDER BY unit_price DESC LIMIT 10;
```

![Результат запиту 13](q13.png)

#### 14. 5 останніх замовлень

```sql
SELECT order_id, order_date, order_status FROM orders ORDER BY order_date DESC LIMIT 5;
```

![Результат запиту 14](q14.png)

#### 15. Перші 8 клієнтів за алфавітом

```sql
SELECT contact_name, city FROM customers ORDER BY contact_name LIMIT 8;
```

![Результат запиту 15](q15.png)


### Рівень 2

#### 16. Клієнти, імена яких починаються на «Іван»

```sql
SELECT contact_name, city FROM customers WHERE contact_name LIKE 'Іван%';
```

Пояснення: У базі прізвище стоїть першим, тому збігів немає; нижче шукаємо Івана як ім'я в середині рядка.

![Результат запиту 16](q16.png)

#### 17. Клієнти з ім'ям Іван (шаблон «містить»)

```sql
SELECT contact_name, city FROM customers WHERE contact_name LIKE '% Іван %';
```

![Результат запиту 17](q17.png)

#### 18. Товари зі словом phone або телефон

```sql
SELECT product_name FROM products WHERE product_name ILIKE '%phone%' OR product_name ILIKE '%телефон%';
```

![Результат запиту 18](q18.png)

#### 19. Самостійно LIKE №1 (початок): товари на 'Samsung'

```sql
SELECT product_name, unit_price FROM products WHERE product_name LIKE 'Samsung%';
```

Пояснення: Пошук моделей одного бренду.

![Результат запиту 19](q19.png)

#### 20. Самостійно LIKE №2 (кінець): email на .ua

```sql
SELECT contact_name, email FROM customers WHERE email LIKE '%.ua';
```

Пояснення: Виділення клієнтів з українськими поштовими доменами.

![Результат запиту 20](q20.png)

#### 21. Самостійно LIKE №3 (містить): товари з '4K'

```sql
SELECT product_name, unit_price FROM products WHERE product_name LIKE '%4K%';
```

Пояснення: Усі телевізори з роздільною здатністю 4K.

![Результат запиту 21](q21.png)

#### 22. Товари від 15000 до 50000 грн (AND)

```sql
SELECT product_name, unit_price FROM products WHERE unit_price > 15000 AND unit_price < 50000;
```

![Результат запиту 22](q22.png)

#### 23. Клієнти з Києва або Львова, юридичні особи

```sql
SELECT contact_name, city, company_name FROM customers WHERE (city = 'Київ' OR city = 'Львів') AND customer_type = 'company';
```

![Результат запиту 23](q23.png)

#### 24. Логіка №1: не Київ і не фізособа

```sql
SELECT contact_name, city, customer_type FROM customers WHERE NOT city = 'Київ' AND customer_type = 'company';
```

Пояснення: Компанії поза столицею.

![Результат запиту 24](q24.png)

#### 25. Логіка №2: дешеві або дуже дорогі товари

```sql
SELECT product_name, unit_price FROM products WHERE unit_price < 5000 OR unit_price > 50000 ORDER BY unit_price;
```

Пояснення: Крайні цінові сегменти асортименту.

![Результат запиту 25](q25.png)

#### 26. Логіка №3: товари в наявності й не зняті з виробництва, дорожчі за 20000

```sql
SELECT product_name, unit_price, units_in_stock FROM products WHERE units_in_stock > 0 AND NOT discontinued AND unit_price > 20000;
```

Пояснення: Актуальні дорогі товари, які можна продати зараз.

![Результат запиту 26](q26.png)

#### 27. Логіка №4: замовлення в обробці або очікуванні з доставкою понад 500

```sql
SELECT order_id, order_status, freight FROM orders WHERE (order_status = 'pending' OR order_status = 'processing') AND freight > 500;
```

Пояснення: Відбір дорогих відправлень, які ще не пішли.

![Результат запиту 27](q27.png)

#### 28. IN: клієнти з міст Київ, Харків, Одеса, Дніпро

```sql
SELECT contact_name, city FROM customers WHERE city IN ('Київ','Харків','Одеса','Дніпро');
```

![Результат запиту 28](q28.png)

#### 29. BETWEEN: товари від 10000 до 30000

```sql
SELECT product_name, unit_price FROM products WHERE unit_price BETWEEN 10000 AND 30000 ORDER BY unit_price;
```

![Результат запиту 29](q29.png)

#### 30. IN самостійно №1: товари категорій 1 і 3

```sql
SELECT product_name, category_id FROM products WHERE category_id IN (1,3);
```

Пояснення: Смартфони та телевізори.

![Результат запиту 30](q30.png)

#### 31. IN самостійно №2: замовлення зі статусами shipped/delivered

```sql
SELECT order_id, order_status FROM orders WHERE order_status IN ('shipped','delivered');
```

Пояснення: Замовлення, які вже покинули склад.

![Результат запиту 31](q31.png)

#### 32. BETWEEN самостійно №1: замовлення 2024 року (за датою)

```sql
SELECT order_id, order_date FROM orders WHERE order_date BETWEEN '2024-01-01' AND '2024-12-31' ORDER BY order_date;
```

Пояснення: Вибірка за календарний період.

![Результат запиту 32](q32.png)

#### 33. BETWEEN самостійно №2: залишок на складі 10–30

```sql
SELECT product_name, units_in_stock FROM products WHERE units_in_stock BETWEEN 10 AND 30;
```

Пояснення: Товари з середнім запасом.

![Результат запиту 33](q33.png)

#### 34. IS NULL: клієнти без назви компанії (фізособи)

```sql
SELECT contact_name, company_name FROM customers WHERE company_name IS NULL;
```

![Результат запиту 34](q34.png)

#### 35. IS NOT NULL: замовлення з датою відправки

```sql
SELECT order_id, shipped_date FROM orders WHERE shipped_date IS NOT NULL ORDER BY shipped_date;
```

Пояснення: Фактично відправлені замовлення.

![Результат запиту 35](q35.png)

#### 36. Комбінація №1: LIKE + AND

```sql
SELECT product_name, unit_price FROM products WHERE product_name LIKE '%Samsung%' AND unit_price > 25000;
```

![Результат запиту 36](q36.png)

#### 37. Комбінація №2: BETWEEN + IN

```sql
SELECT product_name, unit_price, category_id FROM products WHERE unit_price BETWEEN 10000 AND 40000 AND category_id IN (1,2,6);
```

![Результат запиту 37](q37.png)

#### 38. Комбінація №3: IN + IS NOT NULL

```sql
SELECT contact_name, city, email FROM customers WHERE city IN ('Київ','Львів') AND email IS NOT NULL;
```

![Результат запиту 38](q38.png)

#### 39. Комбінація №4: LIKE + OR + NOT

```sql
SELECT product_name FROM products WHERE (product_name LIKE '%Apple%' OR product_name LIKE '%iPhone%') AND NOT discontinued;
```

![Результат запиту 39](q39.png)

#### 40. Комбінація №5: BETWEEN + NOT IN

```sql
SELECT order_id, order_date, order_status FROM orders WHERE order_date BETWEEN '2024-01-01' AND '2024-12-31' AND order_status NOT IN ('pending');
```

![Результат запиту 40](q40.png)

#### 41. Сортування за кількома полями №1

```sql
SELECT contact_name, city, customer_type FROM customers ORDER BY city, contact_name;
```

![Результат запиту 41](q41.png)

#### 42. Сортування за кількома полями №2

```sql
SELECT product_name, category_id, unit_price FROM products ORDER BY category_id ASC, unit_price DESC;
```

![Результат запиту 42](q42.png)

#### 43. Сортування за кількома полями №3

```sql
SELECT order_id, order_status, order_date FROM orders ORDER BY order_status, order_date DESC;
```

![Результат запиту 43](q43.png)

#### 44. Пагінація №1: сторінка 1 (по 5 товарів)

```sql
SELECT product_id, product_name, unit_price FROM products ORDER BY product_id LIMIT 5 OFFSET 0;
```

![Результат запиту 44](q44.png)

#### 45. Пагінація №2: сторінка 2 (по 5 товарів)

```sql
SELECT product_id, product_name, unit_price FROM products ORDER BY product_id LIMIT 5 OFFSET 5;
```

![Результат запиту 45](q45.png)


## Висновки

У лабораторній роботі створено хмароподібне (локальне) середовище PostgreSQL з навчальною базою «ТехноМарт», вивчено структуру таблиць і виконано запити рівнів 1 і 2: вибірка, фільтрація (WHERE, LIKE, IN, BETWEEN, IS NULL), логічні оператори, сортування та пагінація.

**Самооцінка**: 4

**Обґрунтування**: виконано всі завдання рівнів 1–2, самостійні запити супроводжено поясненнями бізнес-логіки; рівень 3 не виконувався.
