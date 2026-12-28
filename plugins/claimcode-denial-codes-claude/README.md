# ClaimCode denial codes

Explain a claim denial code in plain English, and add a payer's own policy for that code when the biller names a payer. This plugin points Claude at ClaimCode's hosted connector (`https://mcp.claimcode.app/mcp`) and adds a skill that says when and how to use it.

## What it does

- Explains an X12 denial code (CARC, RARC, adjustment group, 277 rejection) and says who carries the balance. No sign-in, and it never uses a weekly analysis.
- Adds the payer's reviewed policy for the code when the biller names a payer. When none is on file it says so instead of guessing.
- Lets you explore a fictional demo practice, and ask for missing payer coverage with a free ClaimCode account.

## Privacy and boundaries

- The connector accepts structured codes only. Do not send patient names, dates of birth, member or claim numbers, free-text notes or remittance files.
- Every answer is informational and needs a qualified biller's review.
- Free accounts get 15 analyses a week. If Claude asks you to sign in again, choose Disconnect, then Connect, then Approve.

## Example prompts

- "What does CARC 197 mean?"
- "Explain RARC N130 on this 835 remittance."
- "Medicare Part B denied with CO-97. What is their policy?"

## Links

- [Privacy policy](https://claimcode.app/legal?tab=privacy-policy)
- [Terms of service](https://claimcode.app/legal?tab=terms-of-service)
- [Support](https://claimcode.app/connector-support): support@claimcode.app

## License

The manifests and skill in this folder are under the MIT License. The hosted ClaimCode service is proprietary.
