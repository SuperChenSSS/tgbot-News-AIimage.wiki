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

