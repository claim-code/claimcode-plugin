# ClaimCode plugin

Installable ChatGPT and Claude packages for the **ClaimCode denial-code connector** (`https://mcp.claimcode.app/mcp`). They teach the host assistant when and how to call ClaimCode's hosted service. The service itself is not in this repository.

## Packages

- `plugins/claimcode-denial-codes-openai/`: OpenAI plugin (`plugin.json`, `mcp.json`, icon, skill).
- `plugins/claimcode-denial-codes-claude/`: Claude plugin (`.claude-plugin/plugin.json`, `mcp.json`, icon, skill, README, license).

## What the connector does

- Explains an X12 denial code (CARC, RARC, adjustment group, 277 rejection) in plain English. No sign-in.
- Adds a payer's reviewed policy for the code when the biller names a payer.
- Lets you explore a fictional demo practice, and ask for missing payer coverage with a free ClaimCode account.

## Privacy and boundaries

The connector accepts structured codes only. Do not send patient names, dates of birth, member or claim numbers, free-text notes or remittance files. Answers are informational and need a qualified biller's review.

- Privacy policy: https://claimcode.app/legal?tab=privacy-policy
- Terms of service: https://claimcode.app/legal?tab=terms-of-service
- Support: https://claimcode.app/connector-support or support@claimcode.app

## License

The manifests and skills in this repository are under the [MIT License](LICENSE). The hosted ClaimCode service is proprietary.

These files are generated from the private ClaimCode repository. Do not edit them here.
