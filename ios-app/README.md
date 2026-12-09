# TradeInFaith iOS-App

Native Hülle (Capacitor 7) um die Web-App. Die App lädt
`https://tradeinfaith.vercel.app`: gleicher Login, gleiche Supabase-Daten,
Updates kommen automatisch über Vercel, ohne neuen Xcode-Build.

## Einmalig auf dem Mac

Voraussetzung: Xcode und Node.js 20+.

```bash
cd ios-app
npm install
npx cap sync ios
npx cap open ios
```

In Xcode:

1. Target **App** → **Signing & Capabilities** → Team: deine Apple-ID
   (Personal Team).
2. Falls die Bundle-ID schon vergeben ist: `ch.tradeinfaith.app` z. B. in
   `ch.tradeinfaith.gian` ändern.
3. iPhone per Kabel anschliessen, oben als Ziel wählen, ▶ drücken.
4. Auf dem iPhone: Einstellungen → Allgemein → VPN & Geräteverwaltung →
   deinem Entwicklerprofil vertrauen.
5. Beim ersten Mal Entwicklermodus aktivieren (Einstellungen → Datenschutz &
   Sicherheit → Entwicklermodus).

## Gratis-Apple-ID: 7-Tage-Limit

Mit einem kostenlosen Account läuft die installierte App nach 7 Tagen ab.
Dann iPhone anschliessen und in Xcode erneut ▶ drücken. Deine Daten bleiben,
weil sie in Supabase liegen.

## Wann neu builden?

Nur bei Änderungen in `ios-app/` (Icon, Name, Berechtigungen, Config).
Änderungen an `index.html` landen über Vercel automatisch in der App.
