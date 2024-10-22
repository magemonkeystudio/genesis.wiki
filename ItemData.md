## ItemData Requirements

ItemData should contain at least two attributes: the material type and the amount.

```yaml
type: STONE
amount: 10
```

---

## Troubleshooting Item Reproduction

If you're having trouble reproducing an item, you can use the following command in-game:

```bash
/bs read
```

While holding the item, this command will display how the item is configured in chat and additionally save the item data in the `plugins/Genesis/ItemDataStorage.yml` file.

