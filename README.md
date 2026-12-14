# Throwing Disc — Minecraft 26.4

Public resource-pack repository for the ThrowingDisc Paper 26.4 plugin.

## Direct server download URL

Use this exact raw ZIP URL in the plugin configuration:

```yaml
resource-pack:
  enabled: true
  public-url: "https://raw.githubusercontent.com/shenixetyyy-gif/Throwing-disc-26.4/main/updated_throwingdisc-resource-pack.zip"
  auto-detect-public-ip: false
  serve-http: false
```

The file is intentionally served from the repository's `main` branch using `raw.githubusercontent.com`; do not use the GitHub HTML page URL.

## Pack verification

- ZIP: `updated_throwingdisc-resource-pack.zip`
- Size: 50,287 bytes
- SHA-1: `af74854ae5e98404f3f92f9a2a883459fcbcbd7e`
- Minecraft pack format: 104
- The ZIP is the same byte sequence embedded in the patched plugin JAR.

The plugin computes the SHA-1 from its embedded ZIP and sends the URL plus that hash to joining players. Keep the hosted ZIP and embedded ZIP identical when updating either one.
