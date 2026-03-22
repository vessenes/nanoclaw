---
name: add-qntm
description: Add qntm as a channel. Uses an existing qntm profile directory and relay websocket subscriptions for two-way messaging.
---

# Add qntm Channel

This skill adds qntm support to NanoClaw, then walks through setup.

## Phase 1: Pre-flight

### Check if already applied

Check if `src/channels/qntm.ts` exists. If it does, skip to Phase 3 (Setup). The code changes are already in place.

### Ask the user

Use `AskUserQuestion` to collect configuration:

AskUserQuestion: Do you already have a qntm profile directory with `identity.json` and `conversations.json`?

If they do, collect the absolute path now. If not, stop and explain that the current qntm integration expects an existing qntm profile directory.

## Phase 2: Apply Code Changes

### Ensure channel remote

```bash
git remote -v
```

If `qntm` is missing, add it:

```bash
git remote add qntm https://github.com/corpollc/nanoclaw-qntm.git
```

### Merge the skill branch

```bash
git fetch qntm main
git merge qntm/main || {
  git checkout --theirs package-lock.json
  git add package-lock.json
  git merge --continue
}
```

This merges in:
- `src/channels/qntm.ts` (qntm channel with self-registration via `registerChannel`)
- `src/channels/qntm.test.ts` (unit tests for relay subscribe/send behavior)
- `src/qntm.ts` and `src/qntm-state.ts` helper files
- `import './qntm.js'` appended to `src/channels/index.ts`
- `@corpollc/qntm` npm dependency in `package.json`
- `QNTM_IDENTITY_DIR` and `QNTM_RELAY_URL` guidance in `.env.example`
- qntm detection in `setup/verify.ts`

If the merge reports conflicts, resolve them by reading the conflicted files and understanding the intent of both sides.

### Validate code changes

```bash
npm install
npm run build
npx vitest run src/channels/qntm.test.ts
```

All tests must pass and build must be clean before proceeding.

## Phase 3: Setup

### Configure environment

Add to `.env`:

```bash
QNTM_IDENTITY_DIR=<absolute-path-to-qntm-profile>
QNTM_RELAY_URL=https://inbox.qntm.corpo.llc
```

`QNTM_RELAY_URL` is optional if the default relay is correct.

Sync to container environment:

```bash
mkdir -p data/env && cp .env data/env/env
```

The container reads environment from `data/env/env`, not `.env` directly.

### Build and restart

```bash
npm run build
launchctl kickstart -k gui/$(id -u)/com.nanoclaw  # macOS
# Linux: systemctl --user restart nanoclaw
```

## Phase 4: Registration

### Get qntm conversation details

Tell the user:

> I need the qntm conversation ID you want NanoClaw to monitor.
>
> The conversation ID is the hex `conv_id` from your qntm profile's `conversations.json`.
> I also need a friendly chat name and whether this should be the main control chat or a trigger-based secondary chat.

Wait for the user to provide:
- conversation ID
- chat name
- whether it is the main chat

### Register the chat

For a main chat (responds to all messages):

```bash
npx tsx setup/index.ts --step register -- --jid "qntm:<conv-id>" --name "<chat-name>" --folder "qntm_main" --trigger "@${ASSISTANT_NAME}" --channel qntm --no-trigger-required --is-main
```

For additional chats (trigger-only):

```bash
npx tsx setup/index.ts --step register -- --jid "qntm:<conv-id>" --name "<chat-name>" --folder "qntm_<group-name>" --trigger "@${ASSISTANT_NAME}" --channel qntm
```

Use lowercase folder names with hyphens where appropriate.

## Phase 5: Verify

### Test the connection

Tell the user:

> Send a qntm text message into the registered conversation:
> - For the main chat: any message works
> - For non-main chats: include the NanoClaw trigger (for example `@Andy hello`)
>
> NanoClaw should reply back into the same qntm conversation.

### Check logs if needed

```bash
tail -f logs/nanoclaw.log
```

### Check qntm registration if needed

```bash
sqlite3 store/messages.db "SELECT * FROM registered_groups WHERE jid LIKE 'qntm:%'"
```

## Troubleshooting

### qntm channel not loading

Check:
1. `QNTM_IDENTITY_DIR` is set in `.env` AND synced to `data/env/env`
2. `QNTM_IDENTITY_DIR` points to a directory containing `identity.json` and `conversations.json`
3. The target conversation exists in `conversations.json`
4. Service is running: `launchctl list | grep nanoclaw` (macOS) or `systemctl --user status nanoclaw` (Linux)

### Messages arrive but NanoClaw does not respond

Check:
1. The qntm conversation is registered in SQLite
2. For non-main chats, the message includes the trigger pattern
3. `tail -f logs/nanoclaw.log` for qntm subscription or decrypt errors

### Messages do not appear at all

Check:
1. The relay URL is reachable
2. The qntm profile directory belongs to the identity that is actually a member of the target conversation
3. The registered JID exactly matches `qntm:<conv-id>` from the profile
