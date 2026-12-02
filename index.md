---
layout: default
title: Privacy Policy
---

# Rally AI — Privacy Policy

**Effective date:** 1 December 2026

Rally AI is a browser extension for people who use the Claude (claude.ai), ChatGPT (chatgpt.com) and Gemini (gemini.google.com) websites. It shows your usage limits for each one, helps you move between their tabs, and keeps a library of chats and prompts you choose to save.

**In short:** everything the extension does happens in your browser. It has no server, no account, no analytics or telemetry, and no advertising. It never sells your data or shares content without your action. It talks to the AI providers you turn on, using your existing session to do what you asked it to do there. The one exception is the Compare page (1.2a): it shows an answer's images from the addresses the provider's own page uses, and it can load common open-source libraries from public code hosts to draw Claude's interactive visuals. Nothing from your chats is sent to those hosts. An optional Obsidian action hands text to the local app only when you choose it.

## 1. What the extension accesses, and why

The extension has no access to any website until you give it. Each provider is off until you turn it on in Settings. Turning one on asks Chrome for permission to access that site. Access to all websites is a separate, optional permission (see 1.6).

### 1.1 Your usage limits

For each provider you turn on, the extension asks that provider's own website for your current usage (for example, "Session: 40% used, resets at 3:00 pm") and your plan name. It uses your existing signed-in session on that site, the same way the site's own usage page does.

- These responses can include account details such as your email address, name, or account and organisation IDs. The extension removes (redacts) these before anything is stored or displayed in its diagnostics.
- ChatGPT requires a short-lived access token for this request. The extension fetches it again each time, holds it only for the duration of that request, and never stores, logs or exports it.
- Gemini requires page tokens. These are kept only in session memory (`chrome.storage.session`), which Chrome clears when the browser closes.

### 1.2 Conversations on provider pages

On the provider pages you've turned on, the extension reads the page to show its in-page features:

- **Prompt timeline:** reads the prompts in the chat you have open (from the page and from the provider's own conversation endpoint), so you can jump between them. This is held in memory only, for the open chat, and is never stored.
- **Copy Q&A:** reads the turns you choose and copies them to your clipboard when you click.
- **Export chat:** reads the current conversation branch when you choose an option under Export chat. Markdown and JSON download it to a file on your device (a `.zip` that also holds the files the AI made in that chat, when there are any; see 1.5); Obsidian, OneNote and Notion put it on your clipboard for that app (1.5). **Continue in** carries it to a new chat in another AI you have turned on (1.5). The result contains unencrypted conversation text, source information and attachment placeholders. Conversation text is not redacted. Raw provider responses and authentication metadata are not included, and credentials, query strings and fragments are removed from the source URL.
- **Response status:** detects whether a reply is still being generated, so it can show status and, if you turn it on, notify you when it finishes.

Conversation content is not permanently stored by the extension, except for the titles of chats you save yourself (1.4). Text and screenshots you explicitly collect are retained temporarily in extension session storage (1.5). Exported files are separate copies you choose to download and control yourself.

### 1.2a Comparing answers (Compare and Send to all)

- **Compare:** when you press Send in Compare and have agreed to it, the extension opens a new chat with each AI you picked, in background tabs, puts your prompt in and sends it once, then reads each answer as it finishes. If the provider restored a draft into that new chat, the draft is set aside, not sent.
- **Send to all:** when you click it in Rally's bar above an AI's message box, the extension sends what you typed there, in that tab, and opens new chats for the other AIs as above. The files you attached in that message box go too, attached in the new ChatGPT and Claude chats before the prompt (Gemini's new chat gets the text only, because it takes files only from a click in its own tab). To do this, the extension keeps its own copy of each file as you pick, drop or paste it into the message box, in that page's memory only. On your click it passes them to the new chats, which receive them once. They wait in the extension's background memory for ten minutes at most, and are never saved to storage.
- **What is kept:** your prompt and the answers (their text, the addresses of their images, snapshots of their diagrams, and the code of Claude's interactive visuals) are kept word for word in `chrome.storage.session`, with how many files went with the prompt (a number, never the files). They're removed when you close the Compare page or dismiss the comparison, when newer comparisons replace it (three are kept), or after six hours at most. They never enter permanent storage, logs, diagnostics or debug exports.
- **Images:** the Compare page shows an answer's images from the addresses the provider's own page shows them at, so your browser downloads them from that provider's image servers. Only the address is stored, never the image.
- **Claude's interactive visuals:** these run on the Compare page inside an isolated page that has no access to the extension, your accounts or your other data. To draw, a visual may load open-source libraries from `cdnjs.cloudflare.com`, `cdn.jsdelivr.net`, `unpkg.com` and `esm.sh`. Those hosts see your IP address and which library was requested, as with any website that loads them. Nothing from your chats is sent to them.
- Stop, or closing the Compare page, sends nothing more. The prompts that were sent go to each provider under its own terms.

### 1.3 Prompts you write and files you attach

- **Prompt library:** the prompts you create are stored on your device, word for word (titles, text, tags, folders, and the values you last filled in). They are not redacted, because redaction would change your prompts. Prompt text is never included in logs, diagnostics or debug info.
- **Inserting and sending:** when you insert a prompt, the extension writes it into the provider's message box in the tab you are using. It sends the message only if you have turned sending on in Settings (it's off by default), or as part of a chain you start and confirm yourself. **Auto run** is off until you turn it on in Settings. It asks you to confirm each run, then sends a chain's steps one at a time in that tab, each after the previous reply has finished, with a countdown you can stop. The message then goes to that provider, the same as if you had typed it.
- **Files:** if a prompt has a file or image input, the file you pick is attached to the provider's message box in that tab. It is held in memory only for that session and never saved by the extension. Once attached, it is uploaded by the provider's own page, under that provider's terms.

### 1.4 Chat library

When you save a chat to the library, the extension stores its address (URL), the provider, the title (by default the tab's title, which you can rename) and the folders you organise it into. Emails in titles and folder names are redacted. The chat's messages are not stored.

### 1.4a Hidden chats, and deleting chats

When you hide chats from a provider's sidebar, the extension stores, for each one, the provider, the conversation's address and id, the title its sidebar row showed, and when you hid it, in `chrome.storage.local` on your device. This only changes what the extension shows: the conversation itself is not changed, moved or archived at the provider. Restoring a chat removes its entry. Titles are stored as shown and are never logged.

When you select chats and confirm **Delete**, the extension asks that provider to delete each one, through the same request the provider's own Delete uses, from the provider's tab and with your signed-in session. Only chats you selected and confirmed are deleted, one request each, and a request that fails is not repeated. Deletion happens at the provider, may be permanent, and the extension keeps no copy of the conversation.

### 1.5 Selected text and clipboard collections

If you select text and use the extension's chip to send it to an AI provider, the selected text stays in the page's memory until you send or dismiss it. When you send it, the extension opens the provider's new-chat page with your text filled in, unsent. Text too long for that, or text bound for Gemini, is copied to your clipboard instead so you can paste it. Only a character count is kept briefly (up to one minute) so the new tab can show a paste hint, never the text.

If you send a selection or a chat to **Obsidian**, the extension replaces your system clipboard with a note containing the text, the title you confirmed, the source URL and capture time (for a chat, also its provider and turn count), then requests the local Obsidian app through its URI handler. Source URL credentials, query strings and fragments are omitted. The text itself is not redacted or sent to an AI. The URI carries a note name and a clipboard instruction, not the note body. The extension stores no note, vault setting or credential and makes no request to a notes-service server.

The extension cannot confirm that Obsidian created the note. The clipboard remains available for manual pasting if the handoff fails. Notes created by Obsidian, including any subsequent syncing, are controlled by your Obsidian settings and that app's data practices.

**Notion** and **OneNote** write the selected text or the chat, its formatting and source metadata to the system clipboard as HTML and plain text. The extension then opens that app's own page in a new tab (a new Notion page, or OneNote on the web), as a link would, and you paste it there yourself. The extension makes no request to either service, stores no access tokens, and does not write to a workspace or notebook. Executable HTML, styles, embedded content and remote image loading are omitted; copied text itself is not redacted.

**Continue in another AI:** when you choose **Continue in** on a chat, the extension reads that conversation, packs it as text and opens a new chat with the AI you picked. If its last answer was cut off, the pack also carries the thinking that answer had reached and what its tools were working on (for example, the text of a file it was writing), so the next AI can finish it. A short conversation arrives in the new chat's message box, unsent, through that provider's own new-chat link (ChatGPT) or filled in by the extension (Claude). A longer one, or one bound for Gemini, waits for the new tab in `chrome.storage.session`, word for word; the new chat shows an **Insert** button, and pressing it puts the conversation in as text or attaches it as a file, without sending. The waiting copy is removed when you insert or dismiss it, when that tab closes, or after two minutes at most. If the AI made files in that chat (for example a PDF, a document or code), choosing **Continue in** or **Export** makes the extension download them from that provider, with your session, the way the provider's own page downloads them. They are attached in the new chat (unsent) or saved in the export's `.zip`. Files on their way to a new chat wait with the conversation, under the same two-minute limit (5 MB in all), and are never stored anywhere else. Nothing is sent until you press Send; once you do, or once a file is attached, that provider handles it under its own terms. The conversation is not redacted, and never enters permanent storage, logs, Diagnostics or debug exports.

**Shared collection:** excerpts you explicitly collect, screenshots you paste/import/capture, their source metadata and an optional prompt are stored verbatim in `chrome.storage.session`, shared across permitted normal tabs. This includes actual image bytes, not just filenames. The collection survives website navigation, page reloads and closing individual tabs. It is removed by Clear, browser-session end, or extension reload/disable/update. No collection content enters permanent storage, sync, logs, Diagnostics or debug exports. Private windows are excluded.

The visible tray supports ordering, removal and clearing. Limits are 20 mixed items, 500,000 text/HTML/metadata characters, 4 MB per PNG/JPEG/WebP image, a 6 MB serialized collection, and a 32,000-character prompt. Available browser session quota may be smaller. No text is silently truncated. Imported/pasted image files do not claim a source page; explicit viewport captures record the captured page's title and a URL without credentials, query strings or fragments.

**Insert** attaches screenshot files and appends the prompt and text clips in the provider chat where you clicked, without sending. When any item came from a page (a selection you saved, or a screenshot captured from the popup), each item goes in numbered with the title and address of its page, so you can trace an answer back to it; that address is part of the message the provider receives once you press Send. Items pasted or dropped into the tray have no source page and carry none. Attaching may cause the provider's page to upload those files before you press Send, under that provider's data practices. The extension verifies the insertion and leaves the batch available for reuse. Clear does not erase copies already uploaded, inserted into a draft, pasted elsewhere or written to the system clipboard.

**Capture screenshot** uses `activeTab` only after you open the extension toolbar popup and click the capture button. It captures the current visible HTTP(S) page, not the browser toolbar or other applications, and rejects private/restricted tabs and a tab that changes during capture. There is no background capture or clipboard monitoring. Screenshots may contain sensitive on-screen content; review them in the tray before inserting them into a provider.

### 1.6 Optional access to all websites

Two optional features need access to every website: showing the navigator ("Rally") on every site, and the send-selection chip on every site. Chrome asks you before granting this, and only when you click to turn one of them on in Settings. You can remove it at any time.

With this access, Chrome lets the extension see the address and title of your tabs. The extension uses it to show its navigator and selection/collection tools. It does not record browsing history. Content you explicitly collect retains its source title/address temporarily in session storage as described in 1.5; shared collection requests require current site access.

### 1.7 Notifications

If you turn alerts on, the extension shows system notifications when you are close to a usage limit or a limit resets. "Response finished" notifications are opt-in, and show the chat's title.

## 2. What is stored, and where

Persisted extension data is stored **only in your browser**, using Chrome's extension storage. Files you explicitly export are saved by your browser to your chosen download location:

| Stored on your device (`chrome.storage.local`) | Held only until the browser closes (`chrome.storage.session`) |
|---|---|
| Latest usage reading per provider (redacted) | Which open tabs belong to which provider |
| Last conversation address per provider | Gemini page tokens |
| Settings, alert history, onboarding progress | Undo snapshots and prompt editor drafts |
| Chat library (addresses, titles, folders); hidden chats (addresses, titles, when hidden) | Files you attached and the state of a running chain |
| Prompt library (word for word) | Send-selection paste hints (a character count) |
| - | Shared collection: text, screenshots, source metadata and prompt (verbatim) |
| - | A conversation on its way to another AI, with the files the AI made (verbatim, two minutes at most) |
| - | A comparison: its prompt, answers and their image addresses (verbatim, six hours at most) |

The extension does not use Chrome Sync, so none of this is copied to your other devices or to Google. It keeps no usage history beyond the latest reading.

## 3. Sharing and selling

- The extension has no server. None of your data is sent to the developer. Content handoffs to a provider or the local Obsidian app happen only as described above and at your direction.
- No data is sold, rented or used for advertising, credit or lending decisions, or for any purpose other than the features described above.
- No analytics, tracking or telemetry of any kind is included.
- The extension does not use any AI service of its own. The only AI services involved are the provider websites you use yourself. Whatever you send to them is handled under their own privacy policies:
  - Anthropic (Claude): <https://www.anthropic.com/legal/privacy>
  - OpenAI (ChatGPT): <https://openai.com/policies/privacy-policy>
  - Google (Gemini): <https://policies.google.com/privacy>

Data leaves your device only when you move it yourself:

- by copying to your clipboard;
- by exporting a conversation, chat library or prompt library to a file (conversation and prompt exports contain unencrypted text);
- by handing selected text or a chat to the local Obsidian app, which may sync the note according to your Obsidian configuration;
- by copying the redacted debug info from Settings → Diagnostics;
- by inserting screenshot attachments or sending a message to a provider (including Compare, Send to all and chains you start).

On the Compare page, your browser also downloads answer images from the providers' image servers and, for Claude's interactive visuals, open-source libraries from the public code hosts named in 1.2a. No chat content is sent to them.

## 4. Limited Use

The use of information received from the extension's permissions adheres to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/policies), including the Limited Use requirements. Data is used only to provide the extension's features. It is not transferred to anyone, not used for advertising, and no person reads it.

## 5. Your control

- **Turn things off:** each provider, each in-page feature and each type of alert can be turned off in Settings.
- **Remove access:** you can withdraw site access in Settings or on Chrome's extensions page (`chrome://extensions`).
- **Delete data:** you can delete saved chats and prompts in the extension at any time. Uninstalling the extension deletes everything it stored.
- **Clear collected content:** remove individual entries or choose Clear in the shared collection. Ordinary navigation, page reloads and hiding the tray do not clear it. A browser-session end or extension reload/disable/update also removes session data. Copies already uploaded or pasted into another app are controlled by that app.
- **Take your data:** the open conversation, chat library and prompt library can be exported to a file. Downloaded files remain until you delete them, independently of uninstalling the extension.

## 6. Security

The extension has no server-side copy of your data. Requests to providers use HTTPS. Usage-account details are redacted before extension storage, and access tokens are never stored. User-selected collection content and screenshots are retained verbatim for the session, not redacted or encrypted by the extension; review them before sharing, inserting or exporting.

## 7. Children

The extension is not directed at children under 13 and does not knowingly handle their data.

## 8. Changes to this policy

If the extension's data practices change, this policy will be updated before the change is released, and the effective date above will change. The full history of this policy is kept in this repository.

## 9. Contact

For questions about this policy or your data, contact the developer at the support email shown on the extension's Chrome Web Store listing.
