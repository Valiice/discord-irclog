# irclog

A Discord theme that makes chat look like an IRC log.

```
2026-07-08 [23:48:18] <@regena>  I just noticed you
2026-07-08 [23:48:31] <@regena>  Talking to that lala, I know from aethy
2026-07-08 [23:49:19] <@xivbestiary>  oh? they apparently have no limits
│ 23:49 <@regena> that reminds me of one i have
2026-07-08 [23:50:02] <@astralsight>  sometimes
```

Grey date, white `[time]` with seconds, blue `<@nick>`. In Discord's Default (cozy) mode you keep
avatars and grouping and only the header is styled.

## Setup (Equicord)

1. If you have Vencord, uninstall it first. Then install Equicord from <https://equicord.org>.
2. Discord Settings > Accessibility > Visual Density > Chat Message Display > **Compact**.
3. Settings > Equicord > Themes > **Online Themes**, paste:
   ```
   https://raw.githubusercontent.com/Valiice/discord-irclog/main/irclog-equicord.theme.css
   ```
4. Settings > Equicord > Plugins > **CustomTimestamps** > on > cog. Set the **Cozy** and **Compact**
   boxes at the top (not the Calendar ones) to:
   ```
   YYYY-MM-DD [[]HH:mm:ss[]]
   ```
5. Quit Discord from the tray icon and start it again. `Ctrl+R` is not enough.

### If it looks wrong

| What you see | Fix |
|---|---|
| Only a grey time like `00:27`, then a big gap before the nick | CustomTimestamps is off. Do step 4, then step 5. |
| `[2026-07-08 23:48:18]` in one white bracket | Format string wrong or Discord not fully restarted. Steps 4 and 5. |
| `[[2026-07-08 ...]]` double brackets | You added `irclog.theme.css`. Use `irclog-equicord.theme.css` only. |
| Some names are white instead of coloured | You use ShowMeYourName. Turn on IrcColors as well; it decides the name colour then, and without it names with no role colour fall back to white. |
| `<@@name>` with a double `@` | ShowMeYourName's Included Names contains an `@`. Use `{user}` (or `{friend, nick, user}`); the theme draws the `@`. |
| Still looks like normal Discord | Step 2, you are in Default mode. |
| Wrong font | DejaVu Sans loads from jsDelivr. Wait a moment or check Equicord's Themes tab for a blocked request. |

## Black Hole version

Same setup as above, but paste this URL in step 3 instead. It loads the Black Hole theme
(Phoenix bundle) for the app and irclog for the chat. Only parts of Black Hole still apply
on current Discord; that is the age of that theme, not this file.

```
https://raw.githubusercontent.com/Valiice/discord-irclog/main/irclog-blackhole.theme.css
```

## Vencord or a source build

Use `irclog.theme.css` (same URL, without `-equicord`) and copy `plugins/ircTimestamps` into
`src/userplugins/`, then `pnpm build`. The plugin renders the date and seconds itself, so
CustomTimestamps is not needed.

## Customise

CSS variables, override them in Settings > Themes > QuickCSS:

```css
:root {
  --irclog-font: "DejaVu Sans", Verdana, "Segoe UI", sans-serif;
  --irclog-size: 14px;
  --irclog-line: 1.65;
  --irclog-text: #dcdcdc;
  --irclog-time: #ffffff;
  --irclog-date: #8a8a8a;
  --irclog-nick: #7aa2f7;   /* fallback, role colours win */
  --irclog-nick-gap: 0.5ch; /* space between ">" and the message text */
}
```
