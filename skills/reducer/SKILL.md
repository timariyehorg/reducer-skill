---
name: reducer
description: Push text or a link to a Reducer podcast inbox so it is read aloud in the user's private podcast feed. Use when the user asks for a spoken or audio summary of what you did or found, an end-of-session recap they can listen to, to "add this to tomorrow's brief" or their podcast, or to send an article to listen to later.
---

# Reducer

Reducer turns text into a private podcast. Each show has an **inbox** of segments.
You push segments; the show's schedule (or the user, in the app) compiles them into an
episode, voices it, and publishes it to the show's RSS feed.

## Setup

Needs two values from the environment. If either is missing, stop and tell the user how to get it.

- `REDUCER_API_KEY`: an API key (`rdc_live_…`), created at https://app.reducerai.com/keys
  on a Pro account (https://reducerai.com/pricing). It is shown once; the user stores it in their shell env. A "Push segments only" key can
  do everything on this page except the duplicate check and one-call episodes; a "Full
  access" key acts as the user on the whole REST API.
- `REDUCER_SHOW`: the show's slug (or id), as in the show's URL in the app, e.g. `daily-brief`.
  If unset, ask the user which show.

Never print the key or write it to a file in the repo.

## Push a segment

```sh
jq -n --arg podcast "$REDUCER_SHOW" --arg title "$TITLE" --arg content "$CONTENT" \
  '{podcast: $podcast, title: $title, content: $content, source: "agent"}' |
curl -sS --fail-with-body https://api.reducerai.com/api/ingest \
  -H "Authorization: Bearer $REDUCER_API_KEY" \
  -H "Content-Type: application/json" --data-binary @-
```

Build the body with `jq` so quotes and newlines in the text stay valid JSON. Success is
HTTP 201 with the segment JSON (`"status": "inbox"`). Optional fields: `intro` (a short
line spoken before the content), `preset` (voice preset slug), `source` (≤120 chars,
shown in the app; name yourself, e.g. `claude-code`).

`content` is spoken verbatim, up to 100,000 characters. Write it for the ear (see below).

## Push a link

Reducer fetches the page and writes a 250-600 word spoken summary into the inbox:

```sh
jq -n --arg url "$URL" '{url: $url}' |
curl -sS --fail-with-body "https://api.reducerai.com/api/podcasts/$REDUCER_SHOW/segments/from-url" \
  -H "Authorization: Bearer $REDUCER_API_KEY" \
  -H "Content-Type: application/json" --data-binary @-
```

422 means the page could not be fetched (paywall, non-public URL); push your own
summary with the segment command instead.

## Job: spoken recap of a session

When the user asks for a spoken summary of what you did or found:

1. Write 150-400 words. Lead with the outcome, then what changed, what is left, and
   anything the user must decide. Title it like `Recap: <project>, <what happened>`.
2. Push it with the segment command, `source` set to your agent name.
3. Tell the user it is in the inbox and will air in the show's next episode.

## Job: add this to tomorrow's brief

When the user says "add this to tomorrow's brief" (or their morning show):

1. If it is a URL, use the link command. Otherwise write a self-contained 100-500 word
   segment that makes sense with no context from this conversation.
2. Push to the brief's show slug.

## What airs pushed segments

Pushing only fills the inbox. It airs when:

- the show has a **schedule** (set in the app), which compiles the inbox and publishes
  on time; or
- the show is a template show such as **Morning Brief**, and it has a
  **Grab from inbox** widget. Without that widget a Morning Brief ignores the inbox.
- or the user compiles and publishes an episode in the app.

If the user expects the segment "tomorrow", tell them this once if you don't know their
show is set up this way.

## Writing for the ear

- Plain sentences. No markdown, tables, bullet symbols, code, or URLs; they are read aloud.
- Spell out what a listener needs: "about twelve hundred users", not "~1.2k".
- Name files and functions only when the listener needs them, and say them simply.
- One topic per segment. Push two segments rather than one that changes subject.

## Duplicates

With a full-access key, search what the user already has before pushing; a high `score`
means the topic is likely covered:

```sh
curl -sS --fail-with-body -G https://api.reducerai.com/api/search \
  --data-urlencode "q=$TOPIC" --data-urlencode "podcast=$REDUCER_SHOW" \
  -H "Authorization: Bearer $REDUCER_API_KEY"
```

A push-only key gets 401 there; then just avoid pushing the same recap twice in a session.

## Job: make an episode now

With a full-access key, one call pushes segments, compiles exactly them into an episode
and starts voicing it, instead of waiting for the schedule:

```sh
jq -n --arg title "$TITLE" --arg notes "$NOTES" --arg content "$CONTENT" \
  '{title: $title, description: $notes, segments: [{content: $content}]}' |
curl -sS --fail-with-body "https://api.reducerai.com/api/podcasts/$REDUCER_SHOW/briefs" \
  -H "Authorization: Bearer $REDUCER_API_KEY" \
  -H "Content-Type: application/json" --data-binary @-
```

201 returns `{episodeId, jobId, feed_url}`; poll `GET /api/episodes/<episodeId>/status`
until `status` is `published`. 429 `over_daily_audio` means the account has less audio
left today than the brief needs; nothing was pushed.

## Errors

- 401 `Invalid API key`: key missing, mistyped, or revoked. Ask the user for a new one.
- 401 `This API key can only push segments`: the call needs a full-access key.
- 404 `Podcast not found`: wrong slug, or the key belongs to another account.
- 403 `email_unverified`: the account must confirm its email before link voicing.
- 403 `plan_required`: the account is on Free; agent pushes need Pro. Tell the user to
  upgrade at https://app.reducerai.com/billing.
- 400: bad body; check `content` is non-empty.

## Everything else

A full-access key reaches the rest of the REST API at `https://api.reducerai.com/api`, as
the user: list shows (`GET /podcasts`), read a show's setup (`GET /podcasts/<show>/setup`),
compile and publish, edit show notes, schedules and story preferences. Shows are addressed
by slug or id. Chat apps without a shell (claude.ai, ChatGPT) connect to the MCP server at
`https://mcp.reducerai.com/mcp` instead.
