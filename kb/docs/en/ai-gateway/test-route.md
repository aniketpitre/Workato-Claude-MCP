---
url: 'https://docs.workato.com/en/ai-gateway/test-route.md'
description: >-
  Send a test request to Model Gateway through the OpenAI-compatible or
  Anthropic-compatible API to confirm a route works.
---

# Test a route

Send a request to Model Gateway's endpoint to confirm a route works.

> **PREREQUISITES**
> 
> The access key you use must have the route you're testing in its **Route(s)** list. Refer to [Create an access key](/en/ai-gateway/access-keys#create-an-access-key).

Authenticate with an access key and pass the route ID as the `model` value. Model Gateway accepts OpenAI-compatible and Anthropic-compatible requests for any route regardless of the provider you use.

## Copy an example request

Model Gateway generates an example request for each route, with the route ID and the Model Gateway URL filled in. The example request uses the OpenAI-compatible format. Refer to [Send a request with cURL](#send-a-request-with-curl) for an Anthropic-compatible request.

Complete the following steps to copy an example request:

1. Go to **Model Gateway > Routes** and click the route you plan to test.
   
2. Click **View example request**.
   
   ![View example request](/assets/view-example-request.BBl7RART.png)_View example request_
   
3. Use the **Language** drop-down menu to select **cURL** or **Python**.
   
4. Click **Copy**.
   
5. Replace `$API_KEY` in the copied request with your access key, then send the request.
   

You can also click **View example request** at the top of any **Model Gateway** tab, such as **Routes** or **Keys**. This example doesn't include a route ID, so replace `$ROUTE` with the route ID you plan to test.

## Send a request with cURL

The following cURL examples show a request for each API:

**OpenAI-compatible**

Replace `<model-gateway-url>` in the following example with the URL shown in the **Access key generated** dialog when you created the access key. Model Gateway resolves the request to the route's provider and model, applies any assigned policy, and returns an OpenAI-compatible chat completion response, regardless of which provider served the request.

```shell
curl <model-gateway-url> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access-key>" \
  -d '{
    "model": "<route-id>",
    "messages": [
      {
        "role": "user",
        "content": "Hello"
      }
    ]
  }'
```

**Anthropic-compatible**

Replace `<model-gateway-host>` in the following example with the host from the URL shown in the **Access key generated** dialog, for example `https://ai.workato.com`. Model Gateway resolves the request to the route's provider and model and applies any assigned policy.

```shell
curl <model-gateway-host>/anthropic/v1/messages \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access-key>" \
  -d '{
    "model": "<route-id>",
    "max_tokens": 1024,
    "messages": [
      {
        "role": "user",
        "content": "Hello"
      }
    ]
  }'
```

Refer to [Connect clients](/en/ai-gateway/connect-clients) to configure Claude Desktop, Claude Code, or the Anthropic SDKs to send requests through Model Gateway.

---
