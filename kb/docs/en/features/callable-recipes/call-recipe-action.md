---
url: 'https://docs.workato.com/en/features/callable-recipes/call-recipe-action.md'
description: >-
  Reference for the Call recipe action in Callable recipes, covering synchronous
  and asynchronous input and output fields used to invoke a recipe.
---

# Callable recipes by Workato - Call recipe actions

There are two types of **Call recipe** actions:

- [Synchronous](#call-recipe-synchronous)
- [Asynchronous](#call-recipe-asynchronous)

> **THIS ACTION IS DEPRECATED**
> 
> These actions have been replaced by the following actions:
> 
> - [**Recipe functions - Call recipe function (asynchronous)**](/en/connectors/recipe-functions/actions/call-recipe-function-asynchronously)
> - [**Recipe functions - Call recipe function (synchronous)**](/en/connectors/recipe-functions/actions/call-recipe-function-synchronously)
> 
> While you can continue to use callable recipes in other recipes, new callable recipes can no longer be created. Check out the [migration guide](/en/features/callable-recipes/migrating-to-recipe-functions-api-recipes) and [Recipe functions FAQ](/en/features/callable-recipes/recipe-functions-faq) for more info.

* * *

## Requirements

To use the actions in this guide, you need:

- **A Callable recipe.** Callable recipes are a type of recipe that can be called from another recipe. Refer to the [Callable recipe docs](/en/features/callable-recipes) to learn more.

* * *

## Call Recipe (Synchronous)

This action calls a recipe and waits for the response before proceeding to the next step in the recipe.

### Limitations

This action is subject to a [timeout limit](/en/recipes/jobs#timeouts). If the timeout limit is exceeded, the job will fail. You can reduce the likelihood of timeout errors by [calling the recipe asynchronously](#call-recipe-asynchronous).

### Input

| Field | Description |
| --- | --- |
| **Recipe to call** | Select from a list of Callable recipes in your workspace. |
| **Recipe input** | The fields defined in the selected Callable recipe's **Input schema**. |

### Output

| Field | Description |
| --- | --- |
| **Job ID** | The ID of the created job. |
| **Job URL** | The URL of the created job. |
| **Reply** | The callable recipe's **Response schema** configuration. |

* * *

## Call Recipe (Asynchronous)

This action calls a recipe and then immediately proceeds to the next step in the recipe. Asynchronous calls are useful for use cases where the successive steps don't depend on the outcome of the callable recipe workflow.

If your workflow involves follow-up steps that occur after long asynchronous calls, use the [Wait for async calls action](/en/features/callable-recipes/wait-for-async-action) to ensure that all asynchronous calls have completed processing.

### Limitations

Asynchronous calls are not guaranteed to be executed in sequence. Use the [Call recipe (synchronous)](/en/features/callable-recipes/call-recipe-action#call-recipe-synchronous) action if your workflow requires steps to be called in sequence.

### Input

| Field | Description |
| --- | --- |
| **Recipe to call** | Select from a list of Callable recipes in your workspace. |
| **Recipe input** | The fields defined in the selected Callable recipe's **Input schema**. |

### Output

**Note**: Since this action does not wait for a response, there will not be any **Reply** output fields.

| Field | Description |
| --- | --- |
| **Job ID ref** | A job ID reference. **Note**: This is not the job ID. |
| **Job URL** | The URL of the created job. |

---

---
url: >-
  https://docs.workato.com/en/features/callable-recipes/return-response-action.md
description: >-
  Reference for the Return response from recipe action in Callable recipes,
  which replies to a recipe call with a status and any returned data.
---

# Callable recipes by Workato - Return response from recipe action

This action responds to the recipe call with a status confirmation together with any data. This action will respond with a data format defined in the [New call for recipe](/en/features/callable-recipes/new-call-trigger) trigger.

> **THIS ACTION IS DEPRECATED**
> 
> This action is deprecated and applies only to legacy callable recipes with the [New call for recipe trigger](/en/features/callable-recipes/new-call-trigger). If you use this action with any other trigger, an error occurs.
> 
> Existing recipes that use this action continue to work. For new recipes, use the [Recipe functions - Return data from a recipe function](/en/connectors/recipe-functions/actions/return-data-from-a-recipe-function) action. Refer to the [Recipe functions FAQ](/en/features/callable-recipes/recipe-functions-faq) for more information.

![Return response from recipe action](/assets/return-response-action.DbN6DvhV.png)_Return response from recipe action_

* * *

## Input

| Input field | Description |
| --- | --- |
| Response type | Select a response (**Success** or **Error**) according to the recipe logic. |
| Reply/Response | Depending on the response type, a relevant input field will be displayed for mapping. |
| Content type | If you select **Raw response** in the trigger, define the response data type here. |
| Error message | If you chose an **Error** response type, provide an appropriate error message here. |

If you are using a REST-enabled recipe, these input fields will also be relevant.

| Input field | Description |
| --- | --- |
| Error code | If you chose an **Error** response type, choose a HTTP error code to respond with. |
| Custom error response? | Select **Yes** to send content of **Error message** input as the response body. |

---
