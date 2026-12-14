# plugin-calls-jitsi

Jitsi Meet: a [Mailflare](https://github.com/hieunc229/mailflare) plugin.

List it in Mailflare's `mailflare.config.json`; the build downloads it:

```json
{ "plugins": { "calls-jitsi": "1.0.0" } }
```

To work on it, clone this repository into `external/calls-jitsi` of a Mailflare checkout. Tests run from Mailflare's folder with `npm test`.
