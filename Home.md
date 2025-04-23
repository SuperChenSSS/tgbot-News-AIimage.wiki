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

<a id="ChatGPT_HKBU"></a>

# ChatGPT\_HKBU

<a id="ChatGPT_HKBU.HKBU_ChatGPT"></a>

## HKBU\_ChatGPT Objects

```python
class HKBU_ChatGPT()
```

A class for interacting with the HKBU ChatGPT service.

**Methods**:

- `submit(message)` - Submits a message to the HKBU ChatGPT service and returns the response.

<a id="ChatGPT_HKBU.HKBU_ChatGPT.submit"></a>

#### submit

```python
def submit(message, model="gemini")
```

Submits a message to either ChatGPT or Gemini API based on the specified model type.

**Arguments**:

- `message` (`str`): The message to send to the API.
- `model` (`str`): The type of model to use ("chatgpt" or "gemini"). Defaults to "gemini".

**Raises**:

- `ValueError`: If an unsupported model type is provided.

**Returns**:

`str`: The response from the API, or an error message.

<a id="news"></a>

# news

<a id="news.latest_news"></a>

#### latest\_news

```python
def latest_news(con="", num_max=10)
```

Fetch the latest news from Google News using SerpAPI.

<a id="chatbot"></a>

# chatbot

<a id="chatbot.app"></a>

#### app

Flask app instance

<a id="chatbot.health_check"></a>

#### health\_check

```python
@app.route("/health_cmy")
def health_check()
```

Health check endpoint.

<a id="chatbot.set_bot_commands"></a>

#### set\_bot\_commands

```python
def set_bot_commands(bot)
```

Sets the bot's menu commands.

<a id="chatbot.set_model"></a>

#### set\_model

```python
def set_model(update: Update, context: CallbackContext) -> None
```

Set the model to be used by the chatbot.

<a id="chatbot.split_message"></a>

#### split\_message

```python
def split_message(text, max_length=TELEGRAM_MAX_MESSAGE_LENGTH)
```

Splits a long message into multiple messages of a maximum length.

<a id="chatbot.echo"></a>

#### echo

```python
def echo(update, context)
```

Echo the user message in lowercase.

**Arguments**:

- `update` (`str`): Make update.message.text to upper case
- `context` (`str`): Reply with context

**Returns**:

`str`: lowercase of the message

<a id="chatbot.hello"></a>

#### hello

```python
def hello(update: Update, context: CallbackContext) -> None
```

Greetings with hello with /hello "keyword".

**Arguments**:

- `update` (`str`): not using the input for this function
- `context` (`str`): Reply with Good day, "keyword"!

<a id="ai_image"></a>

# ai\_image

<a id="ai_image.mount_s3"></a>

#### mount\_s3

```python
def mount_s3(file_name, data)
```

Mounts the file to S3 bucket.

<a id="ai_image.generate_img"></a>

#### generate\_img

```python
def generate_img(command="")
```

Generates an image using the Gemini API.

