# Changelog

## 2.1.0

- changed package `Resend.v2`
- personal data sent by operation `emails.send`: EmailAttachment.content to the address its connection gives
- personal data sent by operation `emails.send`: EmailAttachment.filename to the address its connection gives
- personal data sent by operation `emails.send`: SendEmailRequest.html to the address its connection gives
- personal data sent by operation `emails.send`: SendEmailRequest.subject to the address its connection gives
- personal data sent by operation `emails.send`: SendEmailRequest.text to the address its connection gives
- personal data sent by operation `emails.send`: Email to the address its connection gives

Jadpo 0.7 asks a provider package to say, for every field it sends, whether
the field can hold personal data. An attachment's name and contents are now
labelled as personal data, since a file may name or describe a person, so an
app's personal-data report lists them as sent to Resend. Its media type is
labelled as never holding any. What is sent hasn't changed. The labels need
Jadpo 0.7.

## 2.0.0

- changed package `Resend.v2`
- retyped type `SendEmailRequest`
- personal data sent by operation `emails.send`: SendEmailRequest.html to the address its connection gives
- personal data sent by operation `emails.send`: SendEmailRequest.subject to the address its connection gives
- personal data sent by operation `emails.send`: SendEmailRequest.text to the address its connection gives
- personal data sent by operation `emails.send`: Email to the address its connection gives

Checked against Resend's documentation for sending an email. The sender and
recipient are now `Email`, the standard type, so an address is checked as one
before it is sent and counted as contact details; the subject and both bodies
are marked as personal data, so an app's personal-data report lists what it
sends to Resend. Jadpo 0.4.0 refuses a provider package whose email addresses
are plain text, so 1.0.0 can't be installed there. An app that sends through
the `email` capability changes only its package, `Resend.v1` to `Resend.v2`;
one that calls `emails.send` itself gives `from` and `to` as `Email`.

## 1.0.0

- first release

Sends the app's email through Resend's API as the `email` capability: each
email rendered by Jadpo goes as one message, its attachments in base64.
