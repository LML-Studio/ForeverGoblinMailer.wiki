# Visual mail desk

**[Download the current ZIP](https://github.com/LML-Studio/ForeverGoblinMailer/releases/download/v2.0.0-preview.2/ForeverGoblinMailer.zip)** · [Installation](https://github.com/LML-Studio/ForeverGoblinMailer/wiki/Install-and-first-use)

![Two named parcels, routed stacks and held items](https://raw.githubusercontent.com/LML-Studio/ForeverGoblinMailer/v2.0.0-preview.2/docs/assets/mail-desk-preview.png)

*Offline layout rendering of the actual Lua panel with synthetic characters and Forever build 71091 assets.*

| Page | What you can see | What a click changes |
| --- | --- | --- |
| Mail desk | Four review actions, their availability, recipient, stack count, routing basis and held items | Review prepares a manifest. The gold Send button submits that manifest. Selecting an item opens its rule. |
| Address book | Every role, including empty assignments, the current owner and your native name | Select a role, then Register this character and Confirm assignment. Removing a role also requires confirmation. |
| Routing rules | Current item destination, recipe users, per-item overrides, family defaults, auction quotes and floor | Inspect an ID or link, choose a destination and Apply item rule. Automatic removes that override. |
| Gold returns | Current wallet, reserve, clean-draft postage when available, and the gold-only amount | Toggle automatic gold and material inclusion. Save a reserve of at least 1g and choose an 8, 15 or 30 second delay. |
| Activity | Pending destination and the last 20 server-accepted letters this login, including contents, gold and postage | After reconciling an uncertain delivery in the native mailbox, confirm clearance of the hold. |
| Appearance | Selected finish, size, spacing and dock state | Choices apply immediately across characters. Drag the illustrated title bar to float the desk. Dock restores automatic placement. |

Open `/fgm` outside a mailbox to manage settings. The mail desk places the reason directly on a blocked dispatch card. Hover a control to see its effect or requirement. A change to routing or gold settings clears the old review so the next approval reflects the new choices.

The final send always checks the real postage and wallet. The ledger labels a missing quote while the mailbox is closed or the current native draft is occupied. [Current native acceptance checklist](https://github.com/LML-Studio/ForeverGoblinMailer/issues/5)
