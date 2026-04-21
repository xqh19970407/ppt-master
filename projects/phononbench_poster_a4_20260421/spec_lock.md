# Execution Lock

> Machine-readable execution contract. Executor MUST `read_file` this before every SVG page. Values NOT listed here must NOT appear in SVGs. For design narrative (rationale, audience, style), see `design_spec.md`.
>
> After SVG generation begins, this file is the canonical source for color / font / icon / image values. Modifications should go through `scripts/update_spec.py` so both this file and the generated SVGs stay in sync.

## canvas
- viewBox: 0 0 1200 1800
- format: Custom Poster 80x120cm

## colors
- bg: #FFFFFF
- secondary_bg: #F4F7FB
- primary: #1E3A5F
- accent: #0F7B6C
- secondary_accent: #C9B037
- text: #1A1A1A
- text_secondary: #4B5563
- text_tertiary: #6B7280
- text_light: #E8F1FA
- border: #D6DEE8
- success: #2E7D32
- warning: #C62828

## typography
- font_family: Microsoft YaHei, PingFang SC, Arial, sans-serif
- title_xl: 62
- title_l: 40
- title_m: 37
- subtitle_l: 34
- subtitle_m: 29
- subtitle_s: 28
- body: 24
- body_l: 21
- body_m: 20
- body_s: 19
- annotation_l: 18
- annotation_m: 17
- annotation: 16
- annotation_s: 27

## icons
- library: chunk
- inventory: chart-bar, database, target, shield-check, book-open, users, bolt, circle-checkmark

## images
- fig_banner: images/PhononBench___p1_0.png
- fig_logo: images/PhononBench___p1_2.png
- fig_platform: images/PhononBench___p1_3.png
- fig_summary: images/PhononBench___p1_4.png
- fig_result_1: images/PhononBench___p1_5.png
- fig_result_2: images/PhononBench___p1_6.png
- fig_result_3: images/PhononBench___p1_7.png

## forbidden
- Mixing icon libraries
- rgba()
- `<style>`, `class`, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<script>`, `<iframe>`, `<symbol>`+`<use>`
- `<g opacity>` (set opacity on each child element individually)
