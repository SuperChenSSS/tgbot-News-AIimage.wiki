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
- `model` (`str`): The type of model to use ("chatgpt" or "gemini"). Defaults to "chatgpt".

**Raises**:

- `ValueError`: If an unsupported model type is provided.

**Returns**:

`str`: The response from the API, or an error message.

