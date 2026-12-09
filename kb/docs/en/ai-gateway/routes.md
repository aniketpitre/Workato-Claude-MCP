---
url: 'https://docs.workato.com/en/ai-gateway/routes.md'
description: >-
  Create, edit, and delete the Model Gateway routes that determine which
  provider and model serves each request.
---

# Routes

A route is the target that serves a request in [Model Gateway](/en/ai-gateway). A route resolves to a provider and model, either directly or through rules. Applications reference a route by its route ID, so you can re-point traffic without editing client code.

## Create a route

Complete the following steps to create a route. The fields depend on the route type you select:

> **PREREQUISITES**
> 
> You must add at least one [provider](/en/ai-gateway/providers#add-a-provider) before you create a route.

> **ROUTE ID NAMING FOR CLAUDE DESKTOP**
> 
> Claude Desktop only accepts route IDs that resemble Claude model IDs, such as `claude-sonnet-4-5` or the generic `anthropic/claude`. Model Gateway generates the route ID from the route name. [Change the route ID](#change-the-route-id) if the route ID doesn't resemble a Claude model ID. Refer to [Connect Anthropic-compatible clients](/en/ai-gateway/connect-clients#connect-anthropic-compatible-clients) for more information.

**Direct**

### Direct route

A direct route sends every request to the same provider and model.

1. Go to **Model Gateway > Routes** and click **\+ Create route**.
   
2. Select **Direct** in the **Select route type** field.
   
   ![Create route](/assets/create-route-direct.BgnE7eFc.png)_Create route_
   
3. Enter a name in the **Route name** field. Model Gateway generates the **Route ID** from the route name. Use the route ID as the identifier in your LLM prompt calls.
   
4. Use the **Location** drop-down menu to select the project or folder where you plan to store this route.
   
5. Use the **Provider** drop-down menu to select an active LLM provider to use for this route. Connect a provider first if none are available.
   
6. Select the model to use for this route in the **Model** field. Choose a suggested model from the list, or enter one manually.
   
7. Optional. Use the **Policy** drop-down menu to select a policy to govern the use of this route.
   
8. Optional. Expand **Limits** and enter the maximum time allowed for a single attempt before it fails in the **Attempt timeout (in seconds)** field. This value must be less than or equal to the request timeout.
   
9. Click **Create**.
   

**Rule-based**

### Rule-based route

A rule-based route sends requests to a provider and model based on rules that match on tags, keys, or parameters. Requests that match no rule use the default provider and model.

1. Go to **Model Gateway > Routes** and click **\+ Create route**.
   
2. Select **Rule-based** in the **Select route type** field.
   
   ![Create route](/assets/create-route-rule.CSU9_4gy.png)_Create route_
   
3. Enter a name in the **Route name** field. Model Gateway generates the **Route ID** from the route name. Use the route ID as the identifier in your LLM prompt calls.
   
4. Use the **Location** drop-down menu to select the project or folder where you plan to store this route.
   
5. Use the **Default provider** drop-down menu to select an active LLM provider to use by default for this route. Connect a provider first if none are available.
   
6. Select the model to use by default for this route in the **Default model** field. Choose a suggested model from the list, or enter one manually.
   
7. Optional. Use the **Policy** drop-down menu to select a policy to govern the use of this route.
   
8. Optional. Expand **Limits** and enter the maximum time allowed for a single attempt before it fails in the **Attempt timeout (in seconds)** field. This value must be less than or equal to the request timeout.
   
9. Click **Create**.
   
10. Define the rules that override the default provider and model. Refer to [Route builder](/en/ai-gateway/route-builder).
    

**Intelligent**

### Intelligent route

An intelligent route sends requests to a provider and model based on the complexity or the intent of the request. Requests that match no rule use the default provider and model.

1. Go to **Model Gateway > Routes** and click **\+ Create route**.
   
2. Select **Intelligent** in the **Select route type** field.
   
   ![Create route](/assets/create-route-intelligent.B_-QDwW9.png)_Create route_
   
3. Enter a name in the **Route name** field. Model Gateway generates the **Route ID** from the route name. Use the route ID as the identifier in your LLM prompt calls.
   
4. Use the **Routing criteria** drop-down menu to select how Model Gateway evaluates requests:
   
   - **Complexity**: Route requests based on how complex they are.
   - **Intent**: Route requests based on the intent of the prompt. Refer to [Intent-based routing](/en/ai-gateway/intent-routing).
   
   A route uses one criterion, so you can't combine complexity rules and intent rules in the same route.
   
   ![Select how to route requests](/assets/create-route-intelligent-route-requests-by.DSOraUep.png)_Select how to route requests_
   
5. Use the **Location** drop-down menu to select the project or folder where you plan to store this route.
   
6. Use the **Default provider** drop-down menu to select an active LLM provider to use by default for this route. Connect a provider first if none are available.
   
7. Select the model to use by default for this route in the **Default model** field. Choose a suggested model from the list, or enter one manually.
   
8. Optional. Use the **Policy** drop-down menu to select a policy to govern the use of this route.
   
9. Optional. Expand **Limits** and enter the maximum time allowed for a single attempt before it fails in the **Attempt timeout (in seconds)** field. This value must be less than or equal to the request timeout.
   
10. Click **Create**.
    
11. Define the rules that override the default provider and model. Refer to [Route builder](/en/ai-gateway/route-builder) for complexity rules, or [Intent-based routing](/en/ai-gateway/intent-routing) to define intents and intent rules.
    

## Route details

Click a route in the **Routes** list to open its details page. The details panel displays the following:

- **Type**: The route type, either **Direct**, **Rule-based**, or **Intelligent**.
- **Route ID**: The identifier to use in your LLM prompt calls.
- **Location**: The project or folder that stores the route.
- **Description**: An optional description for the route. Click **Edit** to add or change it.
- **Created**: The date and time the route was created.

Click the edit icon next to the route name to rename the route. Renaming a route doesn't change its route ID, so applications that call the route keep working.

Click **View example request** to view a sample request for the route in cURL or Python. Refer to [Copy an example request](/en/ai-gateway/test-route#copy-an-example-request).

### Change the route ID

Applications call a route by its route ID.

> **REQUESTS WITH THE PREVIOUS ROUTE ID FAIL**
> 
> Requests that still use the current route ID fail after you change it. Update those clients to use the changed route ID, including client settings that store it, such as `ANTHROPIC_MODEL` for Claude Code. Refer to [Connect clients](/en/ai-gateway/connect-clients) for more information.

Complete the following steps to change the route ID:

1. Go to **Model Gateway > Routes** and click the route you plan to update.
   
2. Click **Rename** under the route ID.
   
3. Enter the new ID in the **Route ID** field.
   
4. Click **Rename**.
   

## Edit a route

Editing a route opens the route builder, where you configure the route on a canvas instead of in a form.

Complete the following steps to edit a route:

1. Go to **Model Gateway > Routes** and click the route you plan to edit.
   
2. Click **Edit** to open the route builder.
   
   ![Edit route](/assets/edit-gateway-route.bSfZ41xv.png)_Edit route_
   
3. Click a step on the canvas to configure it:
   
   - Click the **New LLM Call** step to change the **Policy** that applies to all requests. Click **Create a policy** if you need a policy that doesn't exist yet.
   - Click a **Route to** step to change its **Provider** and **Model**.
4. Click **Save**, then click **Exit** to leave the route builder.
   

Refer to [Route builder](/en/ai-gateway/route-builder) to add rules to a rule-based or intelligent route, or [Intent-based routing](/en/ai-gateway/intent-routing) to define intents for an intelligent route that routes by intent.

## Delete a route

Complete the following steps to delete a route:

1. Go to **Model Gateway > Routes**.
   
2. Click the **...** (ellipsis) menu for the route you plan to delete, then click **Delete**.
   
3. Click **Delete** to confirm.
   

> **KEYS STOP FUNCTIONING**
> 
> Any access key that uses a deleted route no longer functions and must be recreated.

## Validation messages

Model Gateway returns the following validation messages when you create or edit a route:

| Field | Message | Condition |
| --- | --- | --- |
| **Attempt timeout (in seconds)** | `Value must be between 1 and 360 seconds.` | The value is outside the supported range. |

---
