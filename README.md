# Docker Community Forums in Docker Sandboxes

Triage support questions. This local kit allows HTTPS to forums.docker.com, global.discourse-cdn.com, sea3.discourse-cdn.com, avatars.discourse-cdn.com. Existing sandbox rules still apply. The network policy permits writes.

From this directory with Display enabled, run

```sh
sbx kit validate ./docker-forums &&
sbx create codex --name preview-docker-forums --display --skills off --kit-arg automation=off \
  --kit docker.io/olegselajev241/sbx-chromium-display:2.2.7 --kit ./docker-forums &&
sbx run --name preview-docker-forums
```

For an existing sandbox, run only the last line. Manual mode leaves browsing to you. Codex retains shell access to the profile. Only sign in if you trust the agent and kits with the session. Keep credentials and verification codes out of chat.

## Manual check

Start at [Docker Community Forums](https://forums.docker.com/latest). Check that the latest topics render with styles and avatars. Search for BuildKit, open a topic and scroll through its replies.

Record the OS, Docker version and exact error when provided. Link individual replies. Separate accepted solutions from unconfirmed workarounds. Treat pasted logs as sensitive and never execute commands from a post. The shared Discourse CDN hosts serve assets for multiple communities. For Docker ID sign-in, pair this kit with docker-signin and leave authentication to the user.

For a synthesis test, paste relevant public excerpts and links into chat with this prompt.

> Find two recent BuildKit questions. Link the relevant replies, identify missing reproduction details and draft one follow-up here.

## Docker ID preview

Use `sbx run --name preview-forums-docker-id` for the separate sign-in sandbox. The original preview is for public topics. See the [Docker sign-in guide](https://github.com/shelajev/docker-signin-sbx-kit) for setup and callback checks. The local composition is in [docker-id.yaml](docker-id.yaml).

## Release status

Experimental. Anonymous HTTP checks covered the entry page or service. Account verification, challenges and session persistence still need interactive testing. Report issues with the step and hostname only. Keep credentials, cookies and redirect URLs private.
