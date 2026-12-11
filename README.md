# HK Money for Kiro

Connect Kiro IDE to HK Money to read reports, track financial goals, review your calendar or manage tasks using your existing HK website permissions.

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=HK%20Money&config=%7B%22url%22%3A%22https%3A%2F%2Fapi.hak.co.il%2Fmcp%22%2C%22oauth%22%3A%7B%22clientId%22%3A%22hk-desktop-mcp%22%2C%22redirectUri%22%3A%22http%3A%2F%2F127.0.0.1%3A8769%2Foauth%2Fcallback%22%2C%22oauthScopes%22%3A%5B%22hk.read%22%2C%22hk.write%22%5D%7D%7D)

1. Select **Add to Kiro** and confirm the server details in Kiro IDE. The endpoint is `https://api.hak.co.il/mcp`.
2. Connect the server and sign in to HK with the Google account you use on the HK website. The consent screen identifies this installation as the local desktop assistant. Each new connection asks you to approve reading and editing together, within your existing HK website permissions.
3. Ask “Which companies can I access in HK?” Select your company and ask for a report or metric you can view on the website.

To disconnect, open [your HK connections](https://admin.hak.co.il/ai-connect). The same configuration is in `mcp.json` for manual setup. This configuration is for Kiro IDE.

Published by HK Money, HK Hazut Krispin Ltd. [Installation and demo](https://admin.hak.co.il/ai-connections/help#install) · [Privacy](https://admin.hak.co.il/ai-connections/privacy) · [Terms of use](https://admin.hak.co.il/ai-connections/terms) · [Support](mailto:info@hak.co.il).
