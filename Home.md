# GPT Console Application

This console application allows you to use OpenAI's GPT-3 API for text generation or editing. It provides a convenient command-line interface with a variety of options to customize the text generation process.

## Table of Contents

- [Command Line Parameters](#command-line-parameters)
- [Using the appSettings.json File](#using-the-appsettingsjson-file)
- [Example Usage](#example-usage)

## Command Line Parameters

Here is a list of the command-line parameters you can use with this application:

- `api-key`: Your OpenAI API key.
- `base-domain`: The base URL for the OpenAI API.
- `prompt`: The prompt for text generation (required).
- `input`: The input text for processing. Combine this with a prompt to trigger edit mode. Also works with stdin for piping commands.
  - **NOTE:** for now, you will also have to set the model to one of the relevant edit models when using this parameter: 
    - code-davinci-edit-001
    - text-davinci-edit-001
- `config`: The path to the `appSettings.json` config file. Defaults to "appSettings.json".
- `model`: The model ID to use. Defaults to "text-davinci-003".
- `suffix`: The suffix that comes after a completion of inserted text.
- `max-tokens`: The maximum number of tokens to generate in the completion. Defaults to 50.
- `temperature`: The sampling temperature to use, between 0 and 2.
- `top-p`: The value for nucleus sampling.
- `n`: The number of completions to generate for each prompt. Defaults to 1.
- `stream`: Whether to stream back partial progress.
- `logprobs`: Include the log probabilities on the most likely tokens.
- `echo`: Echo back the prompt in addition to the completion.
- `stop`: Up to 4 sequences where the API will stop generating further tokens.
- `presence-penalty`: Penalty for new tokens based on their presence in the text so far.
- `frequency-penalty`: Penalty for new tokens based on their frequency in the text so far.
- `best-of`: Generates `best_of` completions server-side and returns the best one. Defaults to 1.
- `logit-bias`: Modify the likelihood of specified tokens appearing in the completion.
- `user`: A unique identifier representing your end-user.

## Using the appSettings.json File

You can use the `appSettings.json` file to specify default values for the command-line parameters. Here's an example of the file's structure:

```json
{
  "OpenAI": {
    "api-key": "your-api-key",
    "base-domain": "https://api.openai.com"
  },
  "GPT": {
    "model": "text-davinci-003",
    "max-tokens": 50,
    "temperature": 1.0,
    "top-p": 0.9,
    "n": 1,
    "stream": false,
    "logprobs": null,
    "echo": false,
    "stop": null,
    "presence-penalty": null,
    "frequency-penalty": null,
    "best-of": 1,
    "logit-bias": null
  }
}
```

The application will use the values specified in this file as defaults. You can override them by providing the corresponding command-line parameters.