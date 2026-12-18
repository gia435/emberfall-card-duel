# DESIGN.md — Emberfall Duel
Arah: "Lantern Table at Dusk" — meja duel kayu gelap diterangi lampion kertas, kartu seperti jimat lukis tangan.
Karakter: hangat, tegang, teatrikal
Dunia: lampion kertas, kayu gelap, tinta emas, bara api
Momen: kartu pemain yang menyala di tangan + ledakan angka damage di tengah meja; chrome lain diam gelap.
Token:
- #160F14 — night plum (latar terdalam)
- #2A1A22 — dark wood (meja/panel)
- #F4E3C2 — parchment (teks utama, muka kartu)
- #FFB84D — lantern amber (aksen utama, energi, tombol)
- #E4572E — ember red (damage, lawan, bahaya)
- #3EC1A7 — tide teal (heal/shield aksen kedua)
Netral:
- --text-muted: tint #F4E3C2 68%
- --border: tint #F4E3C2 18%
Tipografi: Georgia, 'Times New Roman', serif (display); system-ui, sans-serif (body/angka)
Signature: kartu jimat berbingkai ganda emas dengan ikon suit SVG besar (Ember/Tide/Thorn/Gale) dan cost orb menyala di pojok.

### Pre-mortem — 3 jebakan AI-slop
1. Gradien ungu-biru generik + kartu putih datar ala dashboard → dicegah: palet plum/amber/parchment, tekstur radial lampion, bingkai kartu ganda, bayangan dalam.
2. Angka kartu kecil tak terbaca di screenshot pairwise → dicegah: cost orb 34px, nilai efek 26px+, nama kartu 17px, kontras parchment di atas gelap.
3. Meja kosong membosankan, lawan tak terasa hadir → dicegah: potret Ash Warden SVG, tangan lawan face-down berornamen, zona "last played" tengah, log duel, partikel bara canvas.

### Modern Web Guidance
source: "fallback" — pola yang dipakai: CSS custom properties untuk token, transform/opacity-only animations (compositor-friendly), prefers-reduced-motion dihormati, fokus keyboard terlihat (:focus-visible), tap target ≥44px, layout fleksibel dengan clamp() dan media query untuk 390px.

```behavior-contract
{
  "initial": [
    { "id": "title-visible", "label": "layar judul + tombol Play saat dimuat", "kind": "text-equals", "selector": "#btn-play", "expected": "▶  Play the Duel" }
  ],
  "actions": [
    { "id": "start", "label": "klik Play → meja duel + tangan 5 kartu", "kind": "click-then-text", "click": "#btn-play", "selector": "#turn-banner", "expected": "Your turn" },
    { "id": "play-card", "label": "tekan 1 → kartu dimainkan / energi berubah atau log bertambah", "kind": "manual-probe", "expected": "log duel bertambah" },
    { "id": "end-turn", "label": "klik End Turn → lawan bergerak lalu giliran kembali / ronde naik", "kind": "manual-probe", "expected": "round indicator naik" }
  ]
}
```

Kontrak interaksi: klik kartu / tombol 1–5 memainkan kartu bila energi cukup; Space/Enter = End Turn; ←/→ memindah fokus kartu; H = How to play; M = mute. Hover kartu terangkat; kartu tak terjangkau energi meredup. Lawan memainkan kartu terlihat satu per satu dengan angka damage melayang.
