# Alexa Smart Home Add-on for Home Assistant

[![Add this add-on repository to your Home Assistant instance.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FPaganosterix%2Fha-alexa-smart-home-addon)

Home Assistant add-on that connects an Alexa Smart Home skill via AWS SQS.
No open ports, no certificate, no Nabu Casa.

This is a maintained fork of [adamirr/ha_addons](https://github.com/adamirr/ha_addons)
(with fixes from [eshubkagel/ha_addons](https://github.com/eshubkagel/ha_addons)).

## What it does

Your Home Assistant never has to be reachable from the internet. Instead:

1. Alexa calls an AWS Lambda function in your own AWS account.
2. The Lambda function puts the request into an Amazon SQS queue.
3. This add-on polls the queue from the inside, forwards the request to Home Assistant's
   Alexa Smart Home API and sends the answer back through SQS.

It is an alternative to the
[official Alexa Smart Home setup](https://www.home-assistant.io/integrations/alexa.smart_home/)
(which needs a public HTTPS URL) and to Home Assistant Cloud. All AWS resources are created
with CloudFormation. The author of the original add-on expects the usage to stay in the
[AWS always-free tier](https://aws.amazon.com/free/); please watch your own bill.

## Installation

Click the badge above, or add `https://github.com/Paganosterix/ha-alexa-smart-home-addon`
under **Settings → Add-ons → Add-on Store → ⋮ → Repositories**.
This needs Home Assistant OS or Supervised (add-on support).

Full setup instructions: [ha_skill/DOCS.md](ha_skill/DOCS.md)

## Changes compared to the original

- AWS Lambda runtime updated from `python3.9` (deprecated) to `python3.12`.
- The add-on no longer stops when Home Assistant cannot be reached; it answers Alexa with an error.
- New option `Manage AWS Stack`: create the CloudFormation stack yourself and run the add-on
  with a minimal IAM user that can only use the SQS queues, instead of a user with `iam:*` rights
  (see [ha_skill/DOCS.md](ha_skill/DOCS.md)).
- `build.yaml` and an additional Lambda permission for the auth Function URL (from the eshubkagel fork).

These changes were prepared with the help of [Claude Code](https://claude.com/claude-code) (Anthropic).

## Status and security notes

- **Experimental.** The changes have been checked statically (syntax, template structure), but
  not yet tested end to end against AWS. Test with a non-critical device first.
- The account linking of this skill is a placeholder: anyone who can enable your skill can
  control the devices you expose to Alexa. Keep the skill in development stage and expose only
  the entities you really need.
- Opening something like a garage door still requires the voice PIN in the Alexa app.
  Don't work around it.
- Use a dedicated AWS account with a budget alert, and prefer the least-privilege setup.

## License

MIT, see [LICENSE](LICENSE). Original work by adamirr.
