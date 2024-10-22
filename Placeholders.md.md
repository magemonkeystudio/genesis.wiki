## Placeholder Usage

- Messages in `messages.yml` file
- ShopItems
    - MenuItem / Price item / Reward item
        - Name
        - Lore
        - Skull owner
    - Commands if RewardType is command/playercommand/opcommand
    - Shop name / shop page if RewardType is shop / shoppage
    - Message
- Maybe in a few more places
> Placeholders can NOT be used as item amount or item material type! 

## Calculation Placeholders

- Use curly brackets `{ }` to perform calculations within text. 
    - You can include placeholders, plain numbers, or PlaceholderAPI placeholders inside the brackets for calculation.
- Calculations for ‘Reward’ or ‘Price’ are not permitted.
- To adjust rewards or prices based on player actions, utilize multipliers in the Configuration settings located in `/genesis/config.yml` file.

---

### Calculation Examples

This simple calculation will instantly be transformed into 10:

```yaml
{5 + 5}
```
