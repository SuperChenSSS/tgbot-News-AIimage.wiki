<a id="Format_md"></a>

# Format\_md

<a id="Format_md.md_convert"></a>

#### md\_convert

```python
def md_convert(text)
```

Convert markdown text to Telegram markdownV2 format.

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

<a id="chatbot.help_command"></a>

#### help\_command

```python
def help_command(update: Update, context: CallbackContext) -> None
```

A placeholder when the command /help is issued.

<a id="chatbot.hello"></a>

#### hello

```python
def hello(update: Update, context: CallbackContext) -> None
```

Greetings with hello with /hello "keyword".

**Arguments**:

- `update` (`str`): not using the input for this function
- `context` (`str`): Reply with Good day, "keyword"!

<a id="chatbot.add"></a>

#### add

```python
def add(update: Update, context: CallbackContext) -> None
```

Add a message to DB when the command /add is issued.

**Arguments**:

- `update` (`str`): args[0] as the keyword
- `context` (`str`): Reply with You have said args[0] for "value" times.

<a id="chatbot.delete"></a>

#### delete

```python
def delete(update: Update, context: CallbackContext) -> None
```

Delete a message when the command /delete is issued.

**Arguments**:

- `update` (`str`): args[0] as the keyword
- `context` (`str`): Reply with You have deleted "keyword".

<a id="chatbot.set"></a>

#### set

```python
def set(update: Update, context: CallbackContext) -> None
```

Set args[0] to args[1] when the command /set is issued.

**Arguments**:

- `update` (`str`): args[0] as the keyword to be changed, args[1] as the new keyword
- `context` (`str`): Reply with args[0] changed to args[1]

<a id="chatbot.get"></a>

#### get

```python
def get(update: Update, context: CallbackContext) -> None
```

Get the number of occurence with keyword: args[0] when the command /get is issued.

**Arguments**:

- `update` (`str`): args[0] as the keyword
- `context` (`str`): Reply with Number of occurence of the keyword.

