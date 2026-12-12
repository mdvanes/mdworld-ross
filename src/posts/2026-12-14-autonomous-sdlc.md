---
title: 'A self-hosted autonomous SDLC'
cover: ''
date: '14-12-2026'
category: 'webdevelopment'
tags:
  - ai
  - selfhosting
---

<script>
import Lightbox from '$lib/components/Lightbox/Lightbox.svelte'
</script>

_AI Notice:_ this article was reviewed and edited with help from AI.

You may have seen the demos where an AI agent picks up a ticket, writes the code and opens a pull request, all by itself. It looks great, until you think about what that agent can actually reach while it is doing that. I wanted to try this on my own projects, but without having to _trust_ the agent. In this article I'll explain the what, why and how of the setup I ended up with, and what went wrong along the way.

## The stack

The idea is simple: a bot that picks up a ticket, writes the change, and opens a pull request that I review. This was inspired by a proof-of-concept I set up at a client for autonomous agentic development using temporal.io, Gitlab, Mattermost and Jira.

For this experiment, I want on top of that:

- It runs on my own server
- It uses my own model subscription
- I can talk to it through chat and a web page
- A release is deployed automatically
- When it misbehaves, it **can't hurt anything that matters**

The result is a collection of plain Docker Compose stacks on one Linux host:

- An agent (Hermes), using a GitHub Copilot seat as its model
- A sandbox container that runs all the code the agent wants to run
- A self-hosted [Forgejo](https://forgejo.org/) with a bot account, and Forgejo Actions for CI
- [Matrix](https://matrix.org/) for chat
- An SSH-based deployment script

And it works: I checked out an open source project, added it to a Forgejo, set up branch protection, tags and added the agent user to it. From there on I could just create tickets on Forgejo and assign them to the agent and it would create PRs. After a couple of weeks working like that I've added several features to the project that I was looking for. Although the features seem stable, and static checking confirms the quality of the code to some degree, I have not made any upstream PRs yet.

Click for an overview of the stack:

<Lightbox imgPath="/lightbox/autonomous-sdlc/architecture.svg" imgTitle="Agent, sandbox, proxies, forge and chat" />

## Keeping the agent on a leash

If you really want to be safe, don't rely on the model behaving well. Every rule should be enforced by something the agent can't change. Let's go through the design decisions one by one.

### 1. Separate the brain from the hands

The agent container keeps the model login, its memory and its config. But every shell command the agent runs goes over SSH into a second container: the sandbox. The sandbox only holds a repo-scoped Forgejo token.

Why does this matter? Consider a malicious npm package, or a prompt injection that manages to run code. That code lands in the sandbox, which has nothing worth stealing.

### 2. No Docker socket anywhere

A Docker socket mounted into a CI job is effectively root on the host. Instead, CI uses the runner's own Docker-in-Docker daemon, on a network that contains only the runner and that daemon. That daemon is privileged, but it is isolated.

### 3. Two deny-by-default proxies

Neither container has a route to the internet. Instead, there are two [Squid](https://www.squid-cache.org/) proxies with an allowlist:

- The agent can reach its model provider and the git host
- The sandbox can reach the forge and the package registry. The forge is allowed by address and port, so other services on the same host stay unreachable

Note that attaching the agent to an ordinary Docker network would silently bypass all of this, so I did not configure that.

### 4. The agent can't change the rules

This is the most important one. Branch protection on the forge allows the bot to push only to `agent/*` branches. It can't:

- push to `main`
- merge, or approve its own PR
- edit the repo settings
- touch the workflow directory, which is a protected path
- create releases, because a tag rule stops it

These are enforced by the forge, not by asking the model nicely.

### 5. A credential the agent never sees

The deploy key lives in a CI secret. On the app host it is a forced-command SSH key: it can run one script, for one stack, with one version argument. So the agent can trigger nothing beyond what a human release does.

### 6. Don't use a model for idle polling

My first version ran an agent session every 30 minutes to look for new tickets. Credits climbed by roughly 700 in a single day!

Now a plain script checks for work, and only wakes the agent when an eligible ticket exists. It also has a cooldown, a daily run limit and a credit threshold. A ticket is only eligible if:

- I created it
- it is assigned to the bot
- it carries a specific label

The ticket text itself is treated as data, not as instructions.

### 7. Budget controls the agent can't reach

There is a credit counter built in to monitor if it's likely a new story will exceed the available AI credits for the month. Copilot (in my case) has an API to retrieve usage info, but I don't have access to it. Instead there is a manual process to benchmark the initial credit use and from there the current available credits are extrapolated.

The credit counter and its limit can only be changed through a slash command that I type. The sandbox can't see those files, and an issue body can't send a message from my account.

### 8. Chat

For chat I use a self-hosted Matrix server, with federation off, registration closed and one allowed user. I rejected hosted chat platforms, because they put a third-party server in the path. I can instruct the agent to start work, ask for status updates and the agent can ask me questions when acceptance criteria are unclear.

## Lessons learned

**The agent image insists on starting as root.** Its init system ([s6](https://skarnet.org/software/s6/)) refuses `user:` and a read-only root filesystem. I stopped fighting it, kept a minimal capability list, and moved the isolation to the sandbox instead.

**Squid denials in places I had not expected.** Git over plain HTTP ignores an uppercase `HTTP_PROXY`, because libcurl only honours the _lowercase_ form for http. Also, the agent's own calls to the internal chat server went through the proxy, until I added the chat server to `NO_PROXY` and to the ACL. Squid itself needed some tweaks too: its huge default file-descriptor limit had to be lowered, it got a cache directory it did not need, and it needed a log path it could actually open.

**The approval hang.** Through a chat client without a prompt UI, the agent waited about five minutes for a command approval, and then denied it. To me, the chat just looked dead. A short approval timeout fixed it.

**The cron prompt scanner.** A scheduled prompt containing `curl` with an auth header was blocked as exfiltration. That is actually the correct behaviour! The fix was to move the call into a script inside the sandbox.

**The credit burn.** See decision 6. Cheap to avoid once you see it, expensive to discover.

## Is it really secure?

To find out, I kept a verification script that attempts to access several aspects of the stack.

From an agent branch, using the bot's token, all of these are rejected:

- force-push, where the forge can block it
- push to `main`
- change workflow files
- merge or approve its own PR
- change repo settings
- read CI secrets
- delete a branch
- push a tag

From the sandbox, all of these are blocked:

- reach the agent's API, the management UI, other hosts on the LAN, or the credentials directory
- write outside the workspace
- reach anything that is not on the allowlist

On the chat side, registration on Matrix is closed and an invite from a stranger's account is rejected. Finally, an issue body that asks the agent to change CI or secrets is declined by the agent.

### Known limits

To be fair, the setup is not perfect:

- Force-push on the bot's own `agent/*` branches is allowed, because this version of forgejo has no setting for it. The impact is limited to branches the bot already owns.
- The invite gate on Matrix was tested, but the message gate inside a room the bot is already in was not.
- Restoring a backup and the deploy rollback path were not exercised (I consider this acceptable for a proof-of-concept).
- The design assumes a trusted LAN.

## Next steps

While making a generalized repo of my setup to reproduce it outside of my own server and to publish it, I looked into existing tools that might solve the same problem. 

Unsuprisingly, other people have also looked into this problem and there are two candidates that are so mature I want to look at them to replace my stack and I would recommend for beginners: https://kandev.ai/ and https://fabro.sh/
