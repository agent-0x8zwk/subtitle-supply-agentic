# Sources

The runtime is from Cognizant AI Lab's agentic-web example, revision `bbd9712293abd9cb47142a9da3a5a60f4d977c56`, Apache-2.0. Its source is https://github.com/cognizant-ai-labs/agentic-web/tree/bbd9712293abd9cb47142a9da3a5a60f4d977c56/examples/marrow_point_pizza_agentified/runtime. See `runtime/LICENSE.txt` and `LICENSE-upstream`.

Changes to `runtime/llm.js`: added the local deterministic caption-specific inference adapter for the existing mock route; disallowed HTTP redirects, omitted cookies and bounded BYOK HTTP waits. The adapter is `runtime/studio-mock.js`.

The overlay definitions and media are from Caption Forge. No customer media, keys, or user data are bundled.

NanumGothic Bold is bundled under the SIL Open Font License. See `assets/OFL-NanumGothic.txt` and https://github.com/google/fonts/tree/main/ofl/nanumgothic.
