# Golden Armor Studio Wiki

Welcome to the knowledge base for the Golden Armor Studio iOS app. If the repo README got you curious, this wiki turns that curiosity into momentum—quick links to build guides, discussions, and everything you need to contribute.

## Why This Matters
- **Powered by community:** we’re building a platform that celebrates Golden Armor’s universe.
- **Real users, real feedback:** join testers, artists, and coders already sharing ideas.
- **Ship faster:** curated build steps and Firebase notes keep you productive.

## Start Building Now
```bash
xcodebuild -scheme "Golden Armor Studio" -configuration Debug -sdk iphonesimulator build
```
- [Build Commands](Build-Commands.md) – detailed notes on running from `bash` to skip the Homebrew `ps` warning.
- [Setup Guide](Setup.md) *(coming soon)* – environment, Firebase provisioning, and launch checklist.

## Join the Discussion
- Issues: [github.com/Golden-Armor-Studios/GoldenArmorStudiosiOS/issues](https://github.com/Golden-Armor-Studios/GoldenArmorStudiosiOS/issues)
- Discussions: [github.com/Golden-Armor-Studios/GoldenArmorStudiosiOS/discussions](https://github.com/Golden-Armor-Studios/GoldenArmorStudiosiOS/discussions)
- Discord: [[Join our Discord](https://goldenarmorstudio.art/community)](https://goldenarmorstudio.art/community)   

## Contribute
Pick a thread, share your prototype, or document a discovery—every update helps the next developer. To publish wiki changes:

```bash
git clone git@github.com:Golden-Armor-Studios/GoldenArmorStudiosiOS.wiki.git
cp -R wiki/* GoldenArmorStudiosiOS.wiki/
cd GoldenArmorStudiosiOS.wiki
git add .
git commit -m "Update wiki home"
git push origin main
```

Let’s make the Golden Armor Studio experience unforgettable.
