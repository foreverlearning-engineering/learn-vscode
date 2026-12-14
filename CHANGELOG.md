# Changelog

## 0.1.22

- The bundled Learn MCP server is `@foreverlearning/learn-mcp` 0.1.22, with docs re-read from the developer site on December 14, 2026. The guide now says how your tutor can see what a learner is doing in your app, under an agreement that includes it, whose pause a refusal is about, and what an erase deletes.

## 0.1.21

- The bundled Learn MCP server is `@foreverlearning/learn-mcp` 0.1.21, with docs re-read from the developer site on December 12, 2026. The workspace profile section now says what your tutor receives from a learner's earlier sessions and from your other products, when it receives it, and what it never receives.

## 0.1.20

- The bundled Learn MCP server is `@foreverlearning/learn-mcp` 0.1.20, with docs re-read from the developer site on December 8, 2026. The security page says each workspace stores its content at rest in one region, the United States or Canada, chosen when you create the workspace, and the shared runtime contract files are the current ones.

## 0.1.19

- The bundled Learn MCP server is `@foreverlearning/learn-mcp` 0.1.19, with docs re-read from the developer site on December 7, 2026, after the Safety API and Memory API release. The guide gains "The workspace profile": what Add to the workspace profile shares after every turn and at each closeout, never anyone's words, and how Use the workspace profile reads it back. The learner id section says the Learn and Conversations Sandboxes never join the workspace profile. The contract files and the runnable examples README are the current ones.

## 0.1.18

- The bundled Learn MCP server is `@foreverlearning/learn-mcp` 0.1.18, with docs re-read from the developer site on December 5, 2026. The guide's error table gains `409 SESSION_BUSY`, `409 DEVELOPER_ERASE_IN_PROGRESS`, `429 DEVELOPER_SANDBOX_LIMIT`, `429 DEVELOPER_MISUSE_COOLDOWN` and `403 DEVELOPER_MISUSE_REVIEW_REQUIRED`, with clearer 401, 403 and 429 rows. The guide also says what you'll see when a message arrives before the earlier turn is done, when a learner's next session starts while an earlier one is open, and when an `error` event arrives after the reply is on screen, how long a request can be recovered, and how uploads, new learners and `setup.posture` behave. `learn_search` answers a code such as `SESSION_BUSY` with the error table first, and the "Four kinds of help" table now lists all four kinds.

## 0.1.17

- The bundled Learn MCP server is `@foreverlearning/learn-mcp` 0.1.17, with docs re-read from the developer site on December 1, 2026. The guide gains "Give learners a path to a person": an "Ask a person" or "Flag this reply" control with every reply, what to do at each safety level, what to give the person who reviews, and keeping the learner's next step honest. `learn_search` now ranks the newest changelog entry on a subject above the older ones it updates, so "free attempts" answers the 100 free attempts entry first.

## 0.1.13

- The bundled Learn MCP server is `@foreverlearning/learn-mcp` 0.1.13, with docs re-read from the developer site on November 30, 2026: the revised prompts for steps 1, 2 and 5, A tutor for my class and Embed (Class now says about 20 minutes), 100 free attempts in every workspace, "Put the task in the session setup" in the guide, and the normal-rate note in the Performance page's Edge cases. `learn_search`, `learn_guide` and `learn_starter_file` say when to use each: search when you don't know where something lives, the guide for the runnable examples, the starter file tool for a kit's finished checkpoint files. The README says 100 free test attempts.

## 0.1.10

- The bundled Learn MCP server is `@foreverlearning/learn-mcp` 0.1.10. `learn_kit` now lists every kit when called with no kit and reads one with a kit id (`learn_kits` is gone). New `learn_search` finds guide sections, pages, contract operations, examples, kits and checkpoint files by plain words, each with the call that reads it. `learn_starter_file` lists a kit's checkpoint folder when given only the kit. The docs, re-read from the developer site on November 29, 2026, now carry the changelog and the Performance page's "Fast and safe, on every turn." notice.

## 0.1.9

- The bundled Learn MCP server is `@foreverlearning/learn-mcp` 0.1.9, with docs re-read from the developer site on November 29, 2026: most turns take under 6 seconds, as the Performance page, the guide's timing section and every kit check now say, the Performance page's new By turn type and Edge cases sections, and learn-tutor-starter's current READMEs.

## 0.1.8

- The bundled Learn MCP server is `@foreverlearning/learn-mcp` 0.1.8, with docs re-read from the developer site on November 29, 2026: the guide's new section on how Learn uses your content, the turn section as the guide now words it, and the Performance page's section on checked-first replies.

## 0.1.7

- The bundled Learn MCP server is `@foreverlearning/learn-mcp` 0.1.7: the kits' finished checkpoint files are learn-tutor-starter's current ones, which show the reply at `display_complete` and act on the safety status when it arrives.

## 0.1.6

- The bundled Learn MCP server is `@foreverlearning/learn-mcp` 0.1.6, with docs of November 29, 2026: the guide's turn, safety and timing sections say the reply and its safety status now arrive early, several seconds before the turn is done, and the test turn reports a raised safety level when Learn sends one.

## 0.1.5

- The bundled Learn MCP server is `@foreverlearning/learn-mcp` 0.1.5: your assistant can now read the developer site's pricing page (both APIs) and integration security page, with `learn_guide` and `page: "pricing"` or `page: "security"`, beside the performance page.

## 0.1.4

- A new description and README opening. The bundled Learn MCP server is `@foreverlearning/learn-mcp` 0.1.4, the same docs (November 29, 2026) and code as 0.1.3 with its new package description.

## 0.1.3

- The bundled Learn MCP server is `@foreverlearning/learn-mcp` 0.1.3, with docs of November 29, 2026: the turn times as the developer site now publishes them, and the performance page (what to expect from turn times, and how to design the wait), which your assistant reads with `learn_guide` and `page: "performance"`.

## 0.1.2

- The bundled Learn MCP server is `@foreverlearning/learn-mcp` 0.1.2: each kit's "what you should see" now carries everything its page says, including how long a reply takes and how to render Learn's Markdown and math, and the starter files are the repository's current ones.

## 0.1.1

- The bundled Learn MCP server is `@foreverlearning/learn-mcp` 0.1.1, with docs of November 28, 2026: the **A tutor for my class** recipe is now one of the verified kits, with its prompt, its check and its finished checkpoint folder, and the guide adds how long sessions work.

## 0.1.0

The first release.

- Registers the Learn MCP server (`@foreverlearning/learn-mcp` 0.1.0, docs of November 26, 2026) with VS Code, bundled in the extension and run with VS Code's own runtime.
- **Learn: Set API key** and **Learn: Remove API key** keep your server key in VS Code's secret storage and hand it to the running server, with no restart.
- **Learn: Open the quick start** and **Learn: Copy the first-tutor prompt**.
- Settings for the API host and your Learn assignment.
