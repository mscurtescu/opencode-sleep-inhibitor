# Seeing when the system is inhibited

GNOME does not show a built-in, always-visible panel icon for “an app is blocking suspend or idle.” This plugin registers a normal GNOME **session** inhibit. For a panel view, use an existing Shell extension (below). For CLI debugging, see [DEVELOPMENT.md](../DEVELOPMENT.md) (troubleshooting).

## What this plugin registers

| Field | Value |
|-------|--------|
| App id | `ai.opencode.desktop` |
| Reason | `OpenCode Agent is actively working` |
| Flags | `suspend` + `idle` |

Mechanism: `gnome-session-inhibit` → GNOME Session Manager D-Bus (`org.gnome.SessionManager`), not `systemd-inhibit` / logind alone.

## Recommended: Inhibition Indicator

**[Inhibition Indicator](https://extensions.gnome.org/extension/6736/inhibition-indicator/)** ([source](https://github.com/monyxie/inhibitionindicator)) is a ready-made GNOME Shell top-bar extension that:

- Shows whether something is preventing sleep
- Lists inhibiting apps and reasons in a menu
- Listens to Session Manager `GetInhibitors` and `InhibitorAdded` / `InhibitorRemoved`

When nothing is inhibiting sleep/idle, the icon shows a green check:

<img src="inhibition-indicator-green.png" alt="Inhibition Indicator panel icon when the system is not inhibited (green check)" width="480">

When an agent is busy you should see **`ai.opencode.desktop`** with reason **OpenCode Agent is actively working** (same path this plugin uses):

<img src="inhibition-indicator-red.png" alt="Inhibition Indicator menu while OpenCode holds an inhibit: ai.opencode.desktop — OpenCode Agent is actively working" width="560">

**Shell versions (extensions.gnome.org):** **45–50** (as of extension v8). It is **not** published for GNOME 42–44.

**Install (Shell ≥ 45):** use the Extensions app / [EGO page](https://extensions.gnome.org/extension/6736/inhibition-indicator/) (browser connector) or Extension Manager. Search for “inhibit” or “Inhibition Indicator”:

<img src="inhibition-indicator-search.png" alt="Extension Manager Browse tab searching for inhibit; Inhibition Indicator listed as installed" width="640">

Settings page:

<img src="inhibition-indicator-settings.png" alt="Inhibition Indicator settings page" width="520">

**Limitation:** the extension does **not** report pure **logind / `systemd-inhibit`** locks. That does not affect this plugin.

## Do not confuse with “keep awake” tools

| Tool | Role |
|------|------|
| **[Caffeine](https://extensions.gnome.org/extension/517/caffeine/)** | Manual toggle that **creates** its own inhibit. It does **not** light up when OpenCode (or Brave, etc.) holds an inhibit. |
| **Inhibit Suspend** and similar one-click extensions | Same: apply an inhibit; they are not a viewer of existing ones. |

Use Caffeine only if you want a personal keep-awake button — not to monitor this plugin.

## Fallback if Inhibition Indicator is unavailable

If your Shell is older than 45 (for example GNOME 42 on some LTS/Pop images), use CLI checks documented in [DEVELOPMENT.md](../DEVELOPMENT.md) (troubleshooting / `gnome-session-inhibit --list` and `task gsi:*`).

Optional: a generic “run a command in the top bar” extension such as [Executor](https://extensions.gnome.org/extension/2932/executor/) can display output from a one-liner. That is unsupported extras; this project does not ship panel tooling.

## Decision guide

| Goal | Use |
|------|-----|
| Panel UI on GNOME Shell ≥ 45 | **Inhibition Indicator** |
| Debug / any Shell | CLI in [DEVELOPMENT.md](../DEVELOPMENT.md) |
| Manual keep-awake | Caffeine (unrelated to this plugin) |
