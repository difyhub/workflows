# VoiceHue TTS Voice ID Checker

**Author:** `voicehue`
**Tags:** `language:english`, `text-to-speech`, `http`, `beginner`
**Dify Version:** `Dify Cloud (tested 2026-12-20, DSL 0.7.0)`

Check the ID, locale and tier of a voice before sending text to a speech service.

## 🚀 How to Use

1. **Set Up API Keys** — None. Import `workflow.yml` into Dify Studio. No model or third-party plugin is required.
2. **Configure Tools** — Allow the HTTP node to read the public VoiceHue voice catalog over HTTPS. It only issues a GET to `https://voicehue.com/v1/voices`. The lookup happens inside Dify. Enter only a public voice ID, never a credential or private text.
3. **Run the Workflow** — In Test Run, use `vh-s3-en-sarah` for a Standard example, then try `example-unknown-voice` to see suggested IDs. The catalog can change.

| Result | What to do next |
| --- | --- |
| LISTED | Compare the locale and inspect the sample speech JSON. |
| CHECK ID | Copy a suggested ID and run the lookup again. |
| CHECK PLAN | Check your account's access to this tier before trying synthesis. |
| UNAVAILABLE | Check the catalog's status and response format. A connection failure may stop the HTTP node before this check runs. |

The template makes no synthesis requests and cannot verify an account's remaining quota. For a separate live test, see [VoiceHue speech request fields and limits](https://voicehue.com/developers?utm_source=github&utm_medium=referral&utm_campaign=owui_difyhub_en). Live synthesis sends text to VoiceHue and consumes allowance.

## 🛠️ Workflow Nodes

* **Start** accepts one public voice ID.
* **HTTP Request** retrieves the shared voice list without an API key.
* **Code** checks the response, matches an exact ID and builds an example only for a Standard voice.
* **End** returns the check, details and optional JSON.

Maintained by the VoiceHue team. We tested both example inputs in Dify Cloud.
