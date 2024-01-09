This article aims to document things that differ between servers hosted using this repository and the real Geometry Dash server on purpose.

## Backwards compatibility
Unlike real GD, this repo aims to be compatible with all Geometry Dash versions. This means that if you create a 3rd party tool meant to interface with the Geometry Dash endpoints directly, you must supply the `gameVersion` and `binaryVersion` POST parameters, otherwise you will be served a version intended for Geometry Dash 1.0 or whatever is the lowest version supported by the endpoint.

Note that the responses won't be period accurate - not only are old responses from most Geometry Dash versions unavailable, the focus here is to just make things work in older versions - older versions may still be served information only meant to be processed by later ones, as long as it can be safely ignored.

Note that you have to enable `$unregisteredSubmissions` in `config/security.php` for versions before 2.0 to work because the server restricts all actions to registered users otherwise.

Also certain features exclusive to older versions have not been implemented yet, notable examples are Top Week and restoreGJItems.

### 1.9
Accounts are disabled in Geometry Dash 1.9 - you can log in but once you log in, the server won't allow you to do anything. This is due to 1.9 lacking any password verification mechanisms while logged in, which means that without this countermeasure, login bypass hacks would be fully working.

## Creator Points
Please refer to the below table for awarded creator points differences:
|           | Real GD | GD-Private-Server|
|-----------|---------|------------------|
| Rated     |    1 CP |             1 CP |
| Featured  |    1 CP |             1 CP |
| Epic      |   1 CP\* |             1 CP |
| Mythic    |       ? |           2 CP\*\* |
| Legendary |       ? |           3 CP\*\* |
| Daily     |    0 CP |             0 CP |
| Gauntlet  |    0 CP |             0 CP |

\* Back in early 2017 Epic levels used to award 2 CP instead of 1, however this has since been changed by RobTop.

\*\* CP Calculation works on (Rated + Featured + (Epic | Mythic | Legendary)) with the epic ratings having their own worth.

Levels that are featured (or any epic type) but not rated will not be worth CP and thus grant nothing, however, if it is rated it's possible to get 5 CP from a single level (Legendary + Rated).

Players also have the option to share CP gained from a single level among multiple people. This option can equally split creator points between multiple people _(example: 1 level awarding 4 CP -> 2 people, including creator: each gets 2 CP, 3 people: each gets 1.333 CP))_. Points gained from the level being a Daily or Gauntlet feature do not count into this split - these still go to the uploader directly.

## Commands
The comments system has built-in commands. Comments beginning with `!` are reserved for these. If the command is successful, the server returns a `insertsomecommandhere executed successfully` - `You've been banned for 0 second! Reason: Command executed successfully`. If it wasn't, the command will appear as a normal comment.

## Account activation
Account activation using e-mail is not implemented. All accounts are activated by default, however server owners do have the option to enable an optional requirement to activate accounts with a captcha in `config/security.php`. The user-facing endpoint for this part of the activation is `tools/activateAccount.php`.

Plans to implement e-mail activation are in the works, mostly intended for VPSs and Dedicated Servers.

## User-based level/demon difficulty voting
This is planned to be implemented in the future.