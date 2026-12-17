# DESIGN.md - Arah Desain Portofolio (Lumen)

## 1. Pattern & Layout
- **Pattern:** Portfolio Grid (Hero (Name/Role) > Project Grid (3 Proyek) > About/Philosophy > Skills > Experience > Contact)
- **Grid & Spacing:** 4/8dp spacing rhythm, responsive grid (1 col mobile, 2 col tablet/desktop), equal padding.

## 2. Style & Vibe
- **Style:** Dark Mode (OLED) - Deep black/midnight blue `#0F172A`, clean minimalist developer aesthetic.
- **Micro-interactions:** Smooth hover lifts (`hover:-translate-y-1`), transition 150-300ms, visible keyboard focus rings.

## 3. Color Palette (Design Tokens)
- `--color-background`: `#0F172A` (Slate 950)
- `--color-foreground`: `#F8FAFC` (Slate 50)
- `--color-primary`: `#1E293B` (Slate 800)
- `--color-card`: `#1B2336`
- `--color-accent`: `#22C55E` (Green 500 / Run green)
- `--color-muted`: `#94A3B8` (Slate 400)
- `--color-border`: `#475569` (Slate 600)

## 4. Typography
- **Primary / Body:** IBM Plex Sans (`sans-serif`)
- **Mono / Accents / Code:** JetBrains Mono (`monospace`)
- **Weights:** 300, 400, 500, 600, 700.

## 5. Motion
- **Scroll motion:** elemen masuk/naik halus saat masuk viewport (reveal on scroll), stagger ringan.
- **Click motion:** feedback tekan/klik pada tombol, kartu, dan link (ripple/scale ringan, tanpa shift layout).
- Hormati `prefers-reduced-motion`.

## 6. Anti-Patterns (Avoid)
- Light mode default
- **Tanpa gradasi warna** (no gradients) — pakai warna solid dari palet saja
- **Tanpa emoji** — icon SVG (Lucide) boleh dan dipakai untuk ikon struktural
- Unlabeled interactive controls atau focus state yang tidak terlihat
