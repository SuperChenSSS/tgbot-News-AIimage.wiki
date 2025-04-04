<a id="mysql_db"></a>

# mysql\_db

<a id="mysql_db.connect_sql"></a>

#### connect\_sql

```python
def connect_sql()
```

Create and connect to the MySQL database.

<a id="mysql_db.fetch_data"></a>

#### fetch\_data

```python
def fetch_data(pool, query, args=None)
```

Fetch the data from DB based on Query.

<a id="mysql_db.insert_news"></a>

#### insert\_news

```python
def insert_news(table, connection, data)
```

Insert news data into the database.

<a id="mysql_db.insert_db"></a>

#### insert\_db

```python
def insert_db(table, connection, timestamp, command, filename)
```

Insert data (timestamp, command, filename) into the database.

<a id="mysql_db.news_db"></a>

#### news\_db

```python
def news_db(connection, table, number, model="gemini")
```

Generates a summary of the latest news from the database.

<a id="mysql_db.gpt_summary"></a>

#### gpt\_summary

```python
def gpt_summary(connection, table, number, model)
```

Generates a summary of history images from the database.

