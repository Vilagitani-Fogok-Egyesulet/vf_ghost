# Newsletter design (2026-12)

Ghost's email template is part of Ghost core, so the newsletter is styled only through each newsletter's
settings (Ghost Admin → Settings → Newsletters → Customize, or the Admin API `PUT /newsletters/<id>/`).
Fonts can only be serif / sans-serif (system fonts in email clients), so the site's fonts appear only in the header image.

- `hirlevel-fejlec.png`: header image, 1200×300 (shown at 600×150). Copy of the site header: dark teal,
  logo mark, "Világítani Fogok / EGYESÜLET · KERECSEND", red/yellow/teal strip.
  Rebuilt from `fejlec.html` (open in Chromium at device scale 2, screenshot the `#b` element).
- Settings applied on staging 2026-12-21 to every newsletter (`header_image` = the uploaded PNG's URL):

```python
footer = ('<p><strong>Világítani Fogok Egyesület</strong> · Kerecsend<br>'
          'Kerecsenden a nehéz sorsú családok, különösen a gyerekek életesélyeiért dolgozunk.</p>'
          '<p><a href="https://vilagitanifogok.hu/tamogatas/">Támogasd a munkánkat</a> · '
          '<a href="https://vilagitanifogok.hu/naplo/">Napló</a> · '
          '<a href="mailto:info@vilagitanifogok.hu">info@vilagitanifogok.hu</a></p>')
design = dict(header_image=url, show_header_icon=False, show_header_title=False, show_header_name=False,
    background_color="#FFFCF7", header_background_color="transparent",
    title_font_category="sans_serif", body_font_category="sans_serif", title_font_weight="bold", title_alignment="left",
    post_title_color="#0E4A43", section_title_color="#0F7D6E", divider_color="#EDE4D8",
    button_color="#D2401F", button_style="fill", button_corners="pill", link_color="#D2401F", link_style="underline",
    image_corners="rounded", show_feature_image=True, show_badge=False, show_comment_cta=False, show_latest_posts=False,
    footer_content=footer)
```

Site setting **accent_color = `#D2401F`** (Settings → Design → Brand → Accent colour). Button cards in posts and Ghost Portal use it, not the newsletter button colour; Ghost's default was pink `#FF1A75`. Integration API keys can't change site settings: set it in Ghost Admin.
