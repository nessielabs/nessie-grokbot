# Changelog

Notable changes to the Nessie skill and Grok Bot / Cursor plugin are documented
here. From 0.1.3 onward, numbered entries track `skill-version.json`; the plugin
manifest has a separate version, labeled explicitly below. Earlier entries use
the plugin version because the skill did not yet have its own version pointer.

History is backfilled from merged pull requests and their final version files.
Dates are UTC merge dates; the pending 0.1.13 entry uses its sync commit date.
Intermediate skill versions 0.1.4 and 0.1.7 never reached `main` separately;
their changes are included in 0.1.5 and 0.1.8. Entries record repository changes,
not independently verified marketplace publication dates.

## 0.1.28 - 2026-12-23

- Skill: when a nessie_grep hit on an AI message includes sessionId, use it with nessie_cat to read the surrounding conversation. The hit ID still identifies the matching message.

## 0.1.27 - 2026-12-21

- Skill: document `nessie_wiki_history_delete`, which permanently erases one past value of a wiki Field. The agent erases only when asked, shows the exact entry first, and corrects a wrong value with `nessie_wiki_set` instead.

## 0.1.26 - 2026-12-21

- Skill: start questions about one person, company, or project from its wiki page when the user's account has a wiki, then follow the page's cited sources for exact or recent details.
- Skill: add a section on the wiki: find pages by Type or title with `nessie_ls`, read them with `nessie_cat`, and edit them like contexts, re-reading a page right before changing its body. Field values change only through `nessie_wiki_set`, with the source noted in `comment`.
- Skill: document `nessie_wiki_types`, `nessie_wiki_enums`, `nessie_wiki_history`, `nessie_wiki_results`, `nessie_wiki_backlinks`, and `nessie_wiki_rebuild`. The agent rebuilds a page only when asked, asks before deleting a page or changing its Type, and points to the Mac app or Mac CLI for setting up Types.
- Skill: have the daily skill sync routine check for updates and ask the user to reply "install" before saving them, because Grok Bot saves skills only on a turn the user typed or when a background task from that turn reports back. It posts nothing when nothing changed and nothing is pending.
- Skill: verify synced skills on the name, description, body, and supporting files Grok Bot keeps, so dropped or reformatted frontmatter no longer counts as a difference.
- Skill: read the rest of `SKILL.md` when Grok Bot cuts it short, and update this skill from the downloaded file instead of the copy shown on load.

## 0.1.25 - 2026-12-20

- Skill: run a Nessie skill by name without installing it. The agent finds it with `nessie_skill_ls`, loads its validated files with `nessie_skill_installable`, and reports any tool the skill needs that is missing.
- Skill: sync Nessie skills and bundles to this bot as private skills. The agent previews changes with `nessie_skill_sync_plan`, installs or updates with `UpdateSkill` after approval, and flags local edits instead of overwriting them. Packages with files outside `scripts/`, `references/` and `assets/` run on demand instead.
- Skill: keep synced skills up to date by default. The first approval also covers future updates and skills added to a bundle, and a daily routine applies them. Ask for a one-time install to skip it.
- Skill: review a skill's failures over a named period, or one failed use, and propose changes before editing.
- Skill: create a skill from a Nessie suggestion when asked, after checking that no existing skill already covers it.
- Skill: document Viewer sharing for individual provider folders, meetings, notes and files.

## 0.1.24 - 2026-12-03

- Skill: add a "Creating Signals" section and document `nessie_signal_list`, `nessie_signal_preview`, `nessie_signal_create`, and `nessie_signal_retire`: reuse an existing signal when one fits, preview a definition on a few of the user's nodes, create it once the user agrees, and ask before overriding a built-in signal or retiring one.
- Skill: add iMessage and SMS to imported messaging, with the `text_message`, `text_conversation`, and `text_contact` kinds for `nessie_query`. `nessie_cat` shows each message's send time as `[sent] Sender: text`, and listing a chat or thread returns its messages newest first with an `offset` column to pass to `nessie_cat` for reading a long chat from that message.
- Skill: list Hermes profiles as shareable with `nessie_sharing_add`, with Viewer access and scope `all` only, like ChatGPT Projects.

## 0.1.23 - 2026-10-22

- Skill: document `startedFrom`, `startedSessions`, and `startedSessionCount` on a session's `nessie_stat`: when resuming or taking over a started session, read its `startedFrom` session for the original brief and decisions, and from a parent, follow `startedSessions` to the work it handed off, such as Claude Desktop side sessions and forks.
- Skill: describe Slack as a `messaging` source alongside Microsoft Teams, and add an "Imported messaging" section: a Slack channel or DM reads as its top-level messages and lists one `slack_thread` per message with replies, a thread reads its parent message and then the replies, and `nessie_stat` reports `threads` and `messages` counts.
- Skill: add a "Structured queries" section for `nessie_query` and `nessie_kind`: list email, meeting, AI session, and messaging nodes by fields, relations, and signals with a CEL `where` expression, plus `select`, `sort`, `owner`, and `limit`/`offset` paging.
- Skill: document the profile edit tools `nessie_edit_profile_field`, `nessie_edit_profile_text`, `nessie_add_profile_card`, and `nessie_remove_profile_card` alongside `nessie_update_profile_card`.
- Skill: explain `nessie_grep` result order: literal, email, header-filtered, and `since` searches return the newest matches first, other searches rank by relevance, and `sort` overrides either. A bounded newest-first search may omit older matches.
- Skill: show `from:`/`to:`/`cc:` lines and the provider's `providerMessageId` and `providerThreadId` on email hits. Read and search synced mail in Nessie, use a mail connector only to draft or send, and find the latest email from or to a person by listing the mailbox with `sender` or `recipient`.
- Skill: document the `platform`, `status`, and `teamId` filters on `nessie_integration_list`.
- Skill: add a "Product feedback" section for `nessie_feedback`, used only when the user asks to send feedback to the Nessie team.

## 0.1.22 - 2026-10-16

- Skill: update the bundled Nessie guidance.

## 0.1.21 - 2026-10-08

- Skill: list skills and skill bundles among the nodes `nessie_sharing_add` can share, passing the UUID from `nessie_skill_ls`. Skill sharing is no longer described as managed only in the Nessie app; only the owner can manage a skill's or bundle's grants.
- Skill: state that skills and bundles accept `viewer` or `editor` with scope `all`, that a bundle grant covers every skill in the bundle, and that `nessie_sharing_get` on a skill inside a shared bundle lists only that skill's own direct grants.

## 0.1.20 - 2026-10-07

- Skill: list Apple Notes and Granola folders and notes among the nodes `nessie_sharing_add` can share, alongside integration accounts, imported provider-chat sessions, ChatGPT Projects, and Nessie contexts and folders.
- Skill: state that these grants are Viewer-only with scope `all`, like ChatGPT Projects: a grant covers the shared folder or note and its live contents, never the rest of the integration, and a shared Granola note includes its transcript.

## 0.1.19 - 2026-10-05

- Skill: document email header filters on `nessie_ls`: pass `sender`, `recipient`, `to`, `cc`, `bcc`, or `subject` with a mailbox root or an email thread as `parentId` to list mail without a search query, for example every thread the user wrote in.
- Skill: explain what each listing returns: a mailbox lists the threads holding a matching message, a thread lists its matching messages, and `recursive: true` lists the matching messages themselves with a `thread` column.
- Skill: state that the filtered listing is complete and newest first with an exact total, is paged with `offset`, and cannot be combined with `name` or `initiated`.

## 0.1.18 - 2026-10-05

- Skill: add a "Skills platform" section for Nessie's managed skill library on hosted MCP: browse with `nessie_skill_ls` and `nessie_skill_stat`, create skills and bundles with `nessie_skill_create` and `nessie_skill_bundle_create`, edit package files with the `nessie_skill_file_*` tools, and check `nessie_skill_validate` after editing.
- Skill: route requests to create a skill to the Nessie skill platform unless the user names another destination, and document rename, move, feedback, and the two-step `nessie_skill_remove` preview that passes the preview's `revision` as `ifRevision`.
- Skill: explain how to install or update a managed skill in an agent that has no Nessie installer, using `nessie_skill_installable` and `packageHash`, after confirming with the user.

## 0.1.17 - 2026-09-29

- Skill: document the provider-neutral `document` group: files from a selected local folder and from a connected SharePoint document library share one shape (folders of extracted-text files), browsed with `nessie_ls` `sourceType: "document"` and searched with `nessie_grep` `type: "document"`.
- Skill: add the provider-neutral `notes` group covering every note-taking app (Obsidian, Apple Notes), and route note, vault, and memo requests to `notes` instead of `obsidian`.
- Skill: replace the "no per-provider values" statement with the narrowing rule: `obsidian` narrows `notes`, and `local_folder` and `sharepoint` narrow `document`, to be used only when the user names that provider.

## 0.1.16 - 2026-09-22

- Skill: document Microsoft Teams as a `messaging` source: teams, channels, threads, and direct or group chats, browsed as a hierarchy with `nessie_ls` and read with `nessie_cat` as sender-attributed messages.
- Skill: add `messaging` to the `nessie_ls` `sourceType` and `nessie_grep` `type` groups, and state that groups are provider-neutral (`meeting` covers every meeting recorder, `messaging` every messaging platform) with no per-provider values.
- Skill: list `local_folder`, `email`, and `messaging` in the source-type guidance that previously omitted them.

## 0.1.15 - 2026-09-18

- Skill: clarify that new direct sharing grants are limited to owned integration accounts, imported provider-chat sessions, ChatGPT Projects, Nessie contexts, and folders; Outlook threads and Nessie-native chats cannot receive new grants.
- Skill: use `nessie_sharing_get` and `nessie_sharing_remove` to inspect and clean up direct grants on any owned node, including legacy or no-longer-shareable kinds.

## 0.1.14 - 2026-09-18

- Skill: require an IANA `timezone` for skill analytics and use the caller's local 30-day window; document independent user-feedback pagination with `feedbackLimit` and `feedbackCursor`.
- Skill: distinguish exhaustive `nessie_grep` pagination from a bounded relevance pool using `exhaustive` and `candidateLimit`; an absent `pageToken` alone does not establish a complete search.
- Skill: document `nessie_sharing_get`, `nessie_sharing_add`, and `nessie_sharing_remove` for inspecting and managing direct grants on owned integrations, sessions, ChatGPT Projects, contexts, and folders, including scope and role restrictions.

## 0.1.13 - 2026-09-17

- Skill: document imported-email search with `type: "email"`, sender/recipient/subject filters, message and thread reads, and `pageToken` pagination in `nessie_grep`.
- Skill: clarify that `nessie_integration_list` discovers personal and incoming shared integration roots, excluding native folders, contexts, and skills.
- Skill: distinguish cloud literal-search behavior from local contiguous-substring matching.

## 0.1.12 - 2026-09-15

- Skill: document recursive `nessie_ls` discovery, Contexts-root sorting, and date filters on each listed row's own updated time.
- Skill: browse ChatGPT Projects as read-only chat directories with Viewer-only grants; list containers without transcript-only filters to discover their subdirectories. ([#12](https://github.com/nessielabs/nessie-grokbot/pull/12))

## 0.1.11 - 2026-09-09

- Skill: browse and search imported Mac and Windows files, read extracted text, and preserve source references in contexts; explain when hosted access requires Cloud Sync. ([#11](https://github.com/nessielabs/nessie-grokbot/pull/11))

## 0.1.10 - 2026-09-03

- Skill: generate the bundled instructions from the shared canonical sources, preserve Grok Bot / Cursor setup and update guidance, and record the upstream commit for future automatic syncs. ([#10](https://github.com/nessielabs/nessie-grokbot/pull/10))

## 0.1.9 - 2026-09-03

- Skill: document skill usage analytics with `nessie_skill_analytics_overview` and `nessie_skill_analytics`, plus hourly token analytics; update connection-verification guidance. ([#9](https://github.com/nessielabs/nessie-grokbot/pull/9))

## 0.1.8 - 2026-09-01

- Skill: discover native Claude Code and Codex memory with the `memory` filter, treat it as read-only project orientation requiring verification, and fall back to provider-specific filters on older hosts. Includes the intermediate 0.1.7 changes. ([#8](https://github.com/nessielabs/nessie-grokbot/pull/8))

## 0.1.6 - 2026-08-30

- Skill: filter session listing, search, stat, and resume workflows by human, agent, or automation initiation while preserving raw execution metadata and traversal constraints. ([#7](https://github.com/nessielabs/nessie-grokbot/pull/7))

## Plugin 0.1.3 - 2026-08-27

- Setup: identify Grok Bot / Cursor traffic with `?client=grokbot` on the hosted MCP URL while preserving native OAuth. The skill remains at 0.1.5. ([#6](https://github.com/nessielabs/nessie-grokbot/pull/6))

## 0.1.5 - 2026-08-25

- Skill: use the provider-neutral `meeting` category for discovery and search across meeting providers, retaining provider-specific filters for explicit requests. Includes the intermediate 0.1.4 changes. ([#5](https://github.com/nessielabs/nessie-grokbot/pull/5))

## 0.1.3 - 2026-08-24

- Skill: check the published version on first use and offer an update with user consent; add the remote version pointer and manual reinstall guidance for existing copies. ([#4](https://github.com/nessielabs/nessie-grokbot/pull/4))

## 0.1.2 - 2026-08-20

- Skill: find named folders and contexts with server-side name filters, following pagination until discovery is complete. ([#3](https://github.com/nessielabs/nessie-grokbot/pull/3))

## 0.1.1 - 2026-08-18

- Skill: answer token and request usage questions with `nessie_analytics`; add analytics examples and connection checks. ([#2](https://github.com/nessielabs/nessie-grokbot/pull/2))

## 0.1.0 - 2026-08-15

- Plugin: introduce the public Grok Bot / Cursor package, bundled Nessie skill, official logo, and URL-only hosted MCP configuration with native OAuth. ([#1](https://github.com/nessielabs/nessie-grokbot/pull/1))
