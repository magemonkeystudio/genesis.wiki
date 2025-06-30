# Language

The `Language` setting in `config.yml` determines which file from the `/lang/` folder is used for all language-related messages.

```yaml
Language: "en-us"
```

### 📁 Available Languages (by default)

- `en-us` – English (by black_ixx)
- `zh-cn` – Simplified Chinese (by lijinhong11)
- `es-es` – Spanish (by FunkyNico)

### 🔄 How it works

Genesis will load messages from the corresponding file in the `lang/` directory:
```plaintext
/plugins/Genesis/lang/en-us.yml
```

If you change this value, restart the server or reload Genesis (`/genesis reload`) to apply the new language file.

> 💡 You can also create your own language file by copying one and renaming it, then updating this setting.
