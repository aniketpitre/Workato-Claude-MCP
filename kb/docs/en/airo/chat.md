---
url: 'https://docs.workato.com/en/airo/chat.md'
description: >-
  Chat with AIRO from anywhere in Workato. AIRO retains conversation context
  across pages.
---

# Chat with AIRO

You can get help, build automations, and manage workflows by chatting with AIRO in Workato. Use the bottom bar to open AIRO or check the status of your chats.

![AIRO's persistent bottom bar](/assets/button.Clap1Xx7.png)_AIRO's persistent bottom bar_

## Open AIRO

You can open AIRO in the following views:

| View | How to open it |
| --- | --- |
| Chat panel | Select **Ask AIRO** or press A+I. The panel opens next to the canvas in the recipe editor. |
| Peek panel | Select the status text or a chat count to see your most recent chats. Refer to [Track chats in the bottom bar](#chat-notifications). |
| Fullscreen view | Select an empty area of the bottom bar, or select the expand icon in the chat panel. |

![The AIRO chat panel opened from Ask AIRO](/assets/chat-panel-ask-airo.CO76VUzP.png)_The AIRO chat panel_

Press Shift+Enter to insert a line break without sending your message.

Select **New chat** to start a separate conversation.

Refer to [Manage chats with AIRO](/en/airo/chat/manage) to find and manage previous conversations.

## Resize the chat panel

Drag the top or left edge of the AIRO chat panel to resize it.

![Resized AIRO chat panel](/assets/resize-chat.CyogTdjd.gif)_Resized AIRO chat panel_

## Track chats in the bottom bar

The bottom bar shows the status of your chats:

- **needs input**: Chats waiting for a response from you.
- **completed**: Chats with a new response to review.
- **working...**: Chats AIRO is still processing.

![The bottom bar showing chats that need input, completed chats, and working chats](/assets/bottom-bar-status.DkT6d4f1.png)_Chat status in the bottom bar_

Select the status text or a chat count in the bottom bar to open the peek panel, which lists your most recent chats.

![The peek panel listing recent chats](/assets/peek-panel.zB7y4PgW.png)_The peek panel_

You can reply to a chat from the peek panel. Replying to a completed chat changes the status to **working...**.

AIRO displays an alert when a response arrives in a chat you're not viewing. Select **Jump in** to open the chat or **X** to dismiss the alert.

## What context does AIRO have?

AIRO automatically understands your context based on what you're currently viewing or working on.

Examples of conversations you can have with AIRO include:

- **On a project page**: "What's this about?" → AIRO explains the project and its assets
- **On the homepage**: "Where is my Hire to Retire project?" → AIRO locates the project and provides a link that you can follow to go to it
- **While viewing a connection**: "What projects are using this connection?" → AIRO lists the projects using the connection

![Context-aware conversations](/assets/context-aware-conversations.Dm8_rvqe.png)_Context-aware conversations_

You can continue your conversation as you navigate between pages. For example, you can start on the homepage, open a project, and navigate to the recipe editor without losing your conversation context. This lets you ask questions such as "Why is this failing?" without re-explaining what "this" refers to.

AIRO creates timestamped section separators when you navigate to a new page and send a message, so you can track what you discussed and where.

![Chat persists across the platform](/assets/chat-persistence.pNYd44T1.png)_Chat persists across the platform_

## When to start a separate chat

By default, one conversation continues across all your Workato tabs. Separate chats each keep their own context and history, which helps when you're:

- Working on different projects simultaneously
- Exploring different solutions to the same problem
- Learning about new features while troubleshooting existing work
- Building multiple unrelated assets

## What happens while AIRO works?

While AIRO works on a request, it displays an "AIRO is working..." message. You can't send another message in this conversation until AIRO responds, but you can:

- Stop the response. Click the stop button, which replaces the send button while AIRO works. AIRO stops within a few seconds.
- Start a new chat to work on something else in parallel, without interrupting the current task.
- Wait for AIRO to finish.

![AIRO chat panel showing an "AIRO is working..." message with the stop button in place of the send button](/assets/airo-is-thinking.CYA9jEOb.png)_AIRO working on a request, with the stop button available to halt the response_

## Rate and copy responses

You can rate each AIRO response and copy it to your clipboard. Rating responses helps Workato improve AIRO's accuracy over time.

![AIRO response with thumbs up, thumbs down, and copy controls visible below the response](/assets/airo-response-feedback.lDbyHn1S.gif)_Rate or copy an AIRO response_

Click **Good response** to mark a response as helpful, or **Bad response** to open a dialog where you can select a reason and add optional notes. You can change or clear your rating at any time. Click **Copy** to copy the response text to your clipboard.

## Rich responses in chat

AIRO organizes information such as job success and failure counts or usage breakdowns into headings, tables, and lists, making it easier to scan than plain text.

![AIRO chat response showing a 90-day usage summary formatted as headings and tables.](/assets/acumen-usage.lX4wk2X9.png)_A 90-day usage summary displayed as headings and tables in chat_

## Build assets in chat

AIRO asks for any information it needs directly in chat, such as [which connection to use](/en/airo/build/recipes#connect-your-apps) for each app in a build.

Assets AIRO creates include a direct link, so you can open a [new recipe](/en/airo/build/recipes), [generated blueprint](/en/airo/blueprints/create), or other asset from the conversation.

You can review the work before committing to it. For example, check [a diff of recipe changes](/en/airo/build/recipes#track-what-airo-changed) or review [the generated blueprint](/en/airo/blueprints/create#generate-your-blueprint) before building its assets.

## Upload files in chat

You can upload files for AIRO to analyze or attach to a [support ticket](#support-tickets-in-chat). Click **Attach files** in the input bar, or drag and drop files onto the input bar on the homepage or in the chat panel.

![AIRO homepage showing the drag-and-drop file upload prompt.](/assets/upload-files.emx-8RVp.png)_Drag and drop files onto the input bar to upload them_

### Supported file types and size

AIRO accepts the following file types, up to 500 MB each:

- **Documents**: PDF, DOC, DOCX, MD, TXT, JSON
- **Images**: PNG, JPG, JPEG
- **Videos**: MP4, MOV, WEBM. AIRO can't analyze videos and can only attach them to a [support ticket](#support-tickets-in-chat).

## Support tickets in chat

You can ask AIRO to file a support ticket when its answers don't resolve your request or you're stuck.

AIRO drafts the ticket with relevant context from the conversation, shows you a summary to review or edit, and submits the ticket after you confirm the summary.

You can also ask AIRO to list open tickets, check a ticket's status, or update its details in chat.

Include the [conversation ID](/en/airo/chat/manage#copy-a-conversation-id) when you file the support ticket.

![AIRO chat response showing a support ticket's status, priority, and a link to view it on Freshdesk.](/assets/manage-support-tickets.BYM4GbiF.png)_Ticket status and details shown in chat_

Use the [Workato support portal](https://support.workato.com) to file a ticket manually if AIRO can't create one.

---
