# 2.2.1-alpha1 (2026-12-20)

## Bug fixes

- Leave Blizzard’s native chat handler untouched on clients with restricted chat values. This addresses the reported party-chat error in WoW Forever. Native channel notices still appear, but Glass can’t customize their formatting on affected clients.
- Preserve Blizzard’s previously visible General chat window setting when Glass takes over, so the startup change does not leave General hidden after disabling Glass. This does not reset existing layouts.

This is a test build. In-game verification of combat chat and disabling Glass is still pending.
