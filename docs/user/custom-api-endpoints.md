# Custom OpenAI-compatible API endpoints

T3 Code's existing Codex CLI provider can be pointed at an OpenAI-compatible endpoint.

## Configure

1. Add or select a Codex instance under **Settings → Providers**.
2. Use the existing Codex CLI setup mode (the managed ChatGPT sign-in mode does not use this endpoint configuration).
3. Set **Custom API base URL** to the API's base URL, for example `https://openrouter.ai/api/v1`.
4. Set **Custom API model** to the model identifier accepted by that endpoint.
5. Set **Custom API key** if the endpoint requires one. The key is stored as a host-side secret.
6. Start a new Codex thread so the provider starts with the updated configuration.

T3 Code configures Codex's custom provider using the Responses API protocol and passes the key through a dedicated environment variable. The endpoint must support the OpenAI Responses API. This setting affects the selected Codex instance only; it does not change other providers.

Leave **Custom API base URL** empty to use the normal Codex configuration.
