# Setting Up your own proxyLLM Google Cloud Functions (GCF)

## Overview

This guide will walk you through the steps to set up proxyLLM Google Cloud Functions (GCF). This Google Cloud Functions allow you to make HTTP request to a LLM based on your prompt and setting.

## Prerequisites

Before you begin, ensure you have the following:

- Google Cloud account

## Usage

To use your GCF, you can simply sent HTTPS request using the link under the TRIGGER tab in your GCF. 

However, you will need to acquire permission either through temporally generated TOKEN obtain from entering the following code into your cloud shell terminal:
```
gcloud auth print-identity-token
```
or
follow the steps in this guide by Google to acquire permission for your calling service:

https://cloud.google.com/functions/docs/securing/authenticating?authuser=1#authenticating_function_to_function_calls

## Testing
In the proxyLLM version 0.1.5, it is not possible to use Test Function prior to the deployment of your GCF due to insufficient memory space that the Test Function's terminal have by default.
If you wish to test your GCF please do so through the Testing tab
![image](https://github.com/llm-proxy/llm-proxy/assets/79017770/06f73aa8-b1d9-4a99-b700-a26ff461a809)

and follow the format for your json input:
```
{
    "prompt": "Your text here"
}
```
then click RUN IN CLOUD SHELL and press enter once the terminal is up.

![image](https://github.com/llm-proxy/llm-proxy/assets/79017770/52e30cba-8cf5-45b7-b7fb-ba915b23c717)

## Steps

1. **Navigate to Cloud Functions:**
   Go to your Google Cloud Console (https://console.cloud.google.com/), and navigate to the Cloud Functions page.

2. **Create Function:**
   Click on the "Create Function" button to create a new function.

3. **Configure Function:**
   - **Environment:** 2nd gen.
   - **Function name** Your choice.
   - **Region** Host server of your choice *Region can only 
   - **Trigger:** HTTP triggers
   - **Authentication** Keep it at Require authentication

4. **Expand Runtime, build, connections and security settings:**
    Change the following setting under RUNTIME
   - **Memory Allocated:** Set to 1 GiB.
   - **CPU:** Set to 583 millis.

5. **Under Runtime Environment Variables:**
   - Add the following environment variables of your choice:
     ```
     OPENAI_API_KEY=ENTER YOUR KEY HERE
     COHERE_API_KEY=ENTER YOUR KEY HERE
     MISTRAL_API_KEY=ENTER YOUR KEY HERE
     LLAMA2_API_KEY=ENTER YOUR KEY HERE
     GOOGLE_PROJECT_ID=ENTER YOUR PROJECT ID
     GOOGLE_APPLICATION_CREDENTIALS=application_default_credentials.json
     HUGGING_FACE_API_KEY=ENTER YOUR KEY HERE
     ```
    
    - Click Next once finish modifying your own setting

6. **Create Your function:**

   - **Runtime:** Choose Python 3.11 as the runtime environment.
   - add the proxyLLM into your dependency
        - In requirements.txt make sure you have the following lines:
            ```
            functions-framework==3.*
            proxyllm == 0.1.5
            ```

   - replace Entry point to llmproxy_call

   - replace the initial code to the following code into your main.py
        ```
        from proxyllm.proxyllm import LLMProxy
        import json
        import os
        import yaml


        def llmproxy_call(prompt):
            """
            Function to make a call to the proxyLLM service using the provided prompt.

            Parameters:
            - prompt: A JSON object containing the prompt to be passed to the proxyLLM service.

            Returns:
            - A dictionary containing the response, response model, and any errors from the proxyLLM service.
            """
            with open("llmproxy.config.yml", "r") as config_file:
                config_data = yaml.safe_load(config_file)
            if "proxy_configuration" in config_data:
                route_type = config_data["proxy_configuration"].get("route_type")

            api_keys = os.environ
            client = LLMProxy(api_key=api_keys,route_type=route_type)
            input_prompt = prompt.get_json().get('prompt', None)
            try:
                output = client.route(prompt=input_prompt)
                return {"response":output.response, "response_model":output.response_model, "error": output.errors}
            except Exception as e:
                raise e 

        def function(request):
            """
            Entry point function for the Google Cloud Function.

            Parameters:
            - request: A Flask request object containing the HTTP request data.

            Returns:
            - A Flask response object with the JSON response and HTTP status code.
            """
            prompt = request.get_json().get('prompt', None)
            if prompt is not None:
                response = llmproxy_call(prompt)
                return response, 200, {'Content-Type': 'application/json'}
            else:
                return 'Prompt is missing', 400
        ```
5. **Create a new file called llmproxy.config.yml by clicking the plus sign**
    -add the following into the file:
    ```
    proxy_configuration:
    route_type: cost

    optional_configuration:
    timeout: 10 # Timeout for request to models
    force_timeout: true # WARNING: This can cause additonal costs!

    provider_settings:
    - provider: OpenAI
        api_key_var: OPENAI_API_KEY # .env name for api key
        max_output_tokens: 256
        temperature: 0.1
        models: # input names of models you want to use (see below for all models provided)
        # Only models specified here will be added to routing pool
        - gpt-3.5-turbo-instruct
        - gpt-3.5-turbo-1106
        - gpt-4
        - gpt-4-32k

    - provider: Llama2
        api_key_var: HUGGING_FACE_API_KEY
        max_output_tokens: 256
        temperature: 0.1
        models:
        - Llama-2-7b-chat-hf
        - Llama-2-7b-chat
        - Llama-2-7b-hf
        - Llama-2-7b
        - Llama-2-13b-chat-hf
        - Llama-2-13b-chat
        - Llama-2-13b-hf
        - Llama-2-13b
        - Llama-2-70b-chat-hf
        - Llama-2-70b-chat
        - Llama-2-70b-hf
        - Llama-2-70b

    - provider: Cohere
        api_key_var: COHERE_API_KEY
        max_output_tokens: 256
        temperature: 0.1
        models:
        - command
        - command-light
        - command-nightly
        - command-light-nightly

    - provider: Mistral
        api_key_var: HUGGING_FACE_API_KEY
        max_output_tokens: 256
        temperature: 0.1
        models:
        - Mistral-7B-v0.1
        - Mistral-7B-Instruct-v0.2
        - Mistral-8x7B-Instruct-v0.1

    - provider: VertexAI
        temperature: 0.1
        project_id_var: GOOGLE_PROJECT_ID
        max_output_tokens: 256
        models:
        - text-bison
        #       #Currently not working
        # - chat-bison

    ```

7. **Create application_default_credentials.json for Google LLM model (optional)**
    - obtain the authentication on google cloud console
    ```
        {
        "client_id": "76....apps.googleusercontent.com",
        "client_secret": "d-....D0Ty",
        "quota_project_id": "Your project ID",
        "refresh_token": "1/....m0D1BkLU",
        "type": "authorized_user"
        }
    ```

8. **Deploy Function:**
   Click on the "Deploy" button to deploy your function to Google Cloud.



