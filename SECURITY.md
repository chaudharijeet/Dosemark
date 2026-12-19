# Security and privacy

Dosemark is a classroom prototype. Do not use it to store real prescriptions, patient information or contact details. Its notices and messages are fictional. It cannot confirm that a medicine is safe.

## What the demo can do

- The browser edition runs PHP and SQLite on your device. Anyone with access to that browser profile could see the practice workspace. The download contains the application code, not a copy of saved records.
- The server edition uses a local MySQL database, PHP sessions, parameterized queries, password hashing and form tokens. The demo permits switching roles within the current workspace. A real service requires independently authenticated staff, audited access and verified notices.
- The photo reader is bundled with the app. Use a fictional label and verify every character. A hand-drawn mark only helps locate the packet.

## Before sharing a copy

Use the published ZIP or a clean Git checkout. Keep Docker bound to localhost. Keep the generated `.env`, database volumes, logs and session data private. Never use a personal password in a demonstration. Check the [browser runtime provenance](browser/README.md#runtime-provenance) before rebuilding.

## Reporting a problem

If GitHub shows **Security → Report a vulnerability**, use that private form. Otherwise contact the repository owner privately. Include the edition, browser version or commit and a description using synthetic records. Never post credentials, actual medicine details or private reports in issues or group chats.
