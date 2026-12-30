# Code Signing

betterFrame releases are **not signed**. The SignPath certificate of the original project, [frame-rust](https://github.com/aliumutidiz/frame-rust), covers only the builds of that repository.

Every release has a `SHA256SUMS.txt`; compare a download with it before you run it:

```powershell
Get-FileHash <the file you downloaded> -Algorithm SHA256
```

## Privacy

betterFrame does not collect or send telemetry, analytics or personal data. It uses the network only for features you use: checking GitHub Releases for updates, browsing or downloading in **Discover** and YouTube import, and the weather for a weather widget (Open-Meteo).
