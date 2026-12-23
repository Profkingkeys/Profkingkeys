# Early AI Adoption — OpenAI, ChatGPT & the New Bing AI (2022–2023)

> Evidence guide for Kingsley Umoh's prompt-engineering and AI-development portfolio. The historical messages listed below were located in an email account controlled by the portfolio owner. **This page intentionally does not publish private inbox messages or authentication links.**

## Portfolio-ready summary

Early ChatGPT adopter since **9 December 2022 (verified first recorded message)**, alongside documented contact from **OpenAI dating to December 2022**, including 2023 ChatGPT/Whisper developer announcements and the GPT-4 launch. Joined Microsoft's **new Bing AI preview waitlist in February 2023** and received an **early-preview access invitation in May 2023**. Today, this interest informs my prompt-engineering practice: writing structured instructions, iterating on outputs, evaluating responses, and building AI-assisted workflows.

**Evidence boundary:** The December 2022 OpenAI announcement establishes a dated OpenAI email connection, **not** an exact ChatGPT account-creation date, a ChatGPT conversation, or an API deployment. A Bing waitlist confirmation documents registration, while its later welcome email documents an invitation to access the early preview—not necessarily actual product usage. The earliest recorded ChatGPT conversation and user-message timestamp are now verified from the owner's personal data export.

## Verified first ChatGPT message — 9 December 2022

The owner downloaded a ChatGPT data export on 23 December 2026. Timestamp metadata was checked across **2,178 conversations and 17,296 user messages**, including all available conversation shards.

[Open the public JSON evidence file →](EARLY_AI_ADOPTION_EVIDENCE.json)

```json
{
  "export_member": "conversations-016.json",
  "conversation_index_zero_based": 32,
  "conversation_metadata": {
    "create_time": 1670618818.108552
  },
  "first_user_message_metadata": {
    "author": {
      "role": "user"
    },
    "create_time": 1670618818.108996
  },
  "decoded_utc": "2022-12-09T20:46:58.108996+00:00",
  "decoded_wat": "2022-12-09T21:46:58.108996+01:00",
  "conversations_inspected": 2178,
  "user_message_timestamps_inspected": 17296,
  "scope": "Earliest recorded message, not account registration."
}
```

This establishes recorded use nine days after ChatGPT's public launch on 30 November 2022. It supersedes the previous rounded account-age estimate. The exact registration date, and any earlier conversation absent from the export, are not established. To reproduce, privately inspect the user's actual exported conversation metadata and find the minimum numeric `create_time` of messages whose author role is `user`. The raw export, IDs and private messages are not published.

## OpenAI email evidence (JSON)

These are metadata-only transcriptions of the previously reviewed original emails. Dates are UTC to the recorded minute; the original private emails are not published.

```json
[
  {
    "platform": "OpenAI",
    "sent_at_utc": "2022-12-15T23:01Z",
    "timestamp_precision": "minute",
    "subject": "New and Improved Embeddings API",
    "sender": "noreply@email.openai.com",
    "evidence": "An OpenAI developer/product announcement reached the account in 2022"
  },
  {
    "platform": "OpenAI",
    "sent_at_utc": "2023-03-07T17:17Z",
    "timestamp_precision": "minute",
    "subject": "API Updates: ChatGPT, Whisper, and Developer Policies",
    "sender": "noreply@email.openai.com",
    "evidence": "OpenAI sent a ChatGPT/Whisper developer update"
  },
  {
    "platform": "OpenAI",
    "sent_at_utc": "2023-03-14T17:47Z",
    "timestamp_precision": "minute",
    "subject": "GPT-4 is here – join the live demo for developers at 1 pm PDT!",
    "sender": "noreply@email.openai.com",
    "evidence": "OpenAI sent a GPT-4 announcement"
  },
  {
    "platform": "OpenAI",
    "sent_at_utc": "2023-07-11T14:17Z",
    "timestamp_precision": "minute",
    "subject": "OpenAI - Verify your email",
    "sender": "noreply@tm.openai.com",
    "evidence": "An OpenAI account email verification request was issued; this alone does not establish completed verification"
  }
]
```

## Microsoft new Bing AI email evidence (JSON)

```json
[
  {
    "platform": "Microsoft new Bing AI",
    "sent_at_utc": "2023-02-15T16:02Z",
    "timestamp_precision": "minute",
    "subject": "You're on the waitlist for the new Bing!",
    "sender": "notifications@email3.bing.com",
    "evidence": "Registration on Microsoft's early AI search waitlist was acknowledged"
  },
  {
    "platform": "Microsoft new Bing AI",
    "sent_at_utc": "2023-05-26T12:12Z",
    "timestamp_precision": "minute",
    "subject": "You're in! Welcome to the new Bing!",
    "sender": "notifications@email3.bing.com",
    "evidence": "Microsoft's early Bing AI preview access invitation was received"
  }
]
```

<details>
<summary>How to reproduce the email evidence (Gmail search queries)</summary>

Sign in to the owner's Gmail account used for these records, open **[Gmail](https://mail.google.com/)**, then copy any entire line below into the Gmail search bar. Search terms are scoped by sender, subject, and date to help avoid unrelated newsletters.

**OpenAI announcement — December 2022**

```text
from:noreply@email.openai.com subject:"New and Improved Embeddings API" after:2022/12/14 before:2022/12/18
```

**Microsoft Bing AI waitlist — February 2023**

```text
from:notifications@email3.bing.com subject:"You're on the waitlist for the new Bing!" after:2023/02/14 before:2023/02/18
```

**OpenAI ChatGPT/Whisper API update — March 2023**

```text
from:noreply@email.openai.com subject:"API Updates: ChatGPT, Whisper, and Developer Policies" after:2023/03/06 before:2023/03/10
```

**OpenAI GPT-4 announcement — March 2023**

```text
from:noreply@email.openai.com subject:"GPT-4 is here" after:2023/03/13 before:2023/03/17
```

**Microsoft Bing AI early-preview invitation — May 2023**

```text
from:notifications@email3.bing.com subject:"You're in! Welcome to the new Bing!" after:2023/05/25 before:2023/05/29
```

**OpenAI email verification request — July 2023**

```text
from:noreply@tm.openai.com subject:"OpenAI - Verify your email" after:2023/07/10 before:2023/07/14
```

**Broad fallback searches** (if punctuation or quoted subject matching is unreliable):

```text
from:(openai.com) after:2022/11/01 before:2024/01/01
```

```text
from:notifications@email3.bing.com after:2023/02/01 before:2023/06/01
```

## How to present original evidence

1. Run the exact Gmail query in the relevant signed-in account and open the original message.
2. For private review, capture the **subject, sender, recipient, and full sent timestamp** in a screenshot, or inspect **More → Show original** to see the original headers.
3. If sharing publicly, redact the personal recipient address, routing IDs, message-ID, verification tokens, and tracking links as appropriate. Never publish an active login or verification link.
4. State what each document proves. An informational email is not proof of an API subscription or use; a waitlist receipt is not proof of access; the May 2023 Bing welcome message **does** confirm that an access invitation was sent.

These search queries are **reproducibility instructions**, not public links to private email messages. A recruiter cannot retrieve the message without permission from the mailbox owner.

</details>

## Historical ChatGPT conversation links

The following are owner-provided historical share links. Their **original conversation timestamps have not been independently verified**; do not label them as 2022 or 2023 without a dated export or equivalent evidence.

- [Historical conversation 1](https://chatgpt.com/s/t_69b8030cbf388191b66834b41e49bb2b)
- [Historical conversation 2](https://chatgpt.com/s/t_69b803df1b688191a46d9c204e5e0663)
- [Historical conversation 3](https://chatgpt.com/s/t_69b80496c5f48191bf43b9f96bfb7fb9)

**Distinction:** Microsoft's new Bing AI preview and OpenAI's ChatGPT are different products. These records are presented separately and are not described as proof of private beta status or privileged access to OpenAI.
