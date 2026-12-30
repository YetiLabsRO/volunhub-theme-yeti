# Blogu' lu' Yeti

Tema site-ului personal yeti.albascout.ro: bară laterală cu logo, fundal închis, articole pe carduri albe (după Twenty Fifteen).

Temă de publicare pentru VolunHub (slug: `yeti`). Este doar șabloane, fișiere
statice și un manifest (`theme.toml`), fără cod Python. Referință completă:
`docs/publishing-themes.md` din repository-ul VolunHub.

## Structură

```
theme.toml                                   manifest: versiune, tokeni, configurare
templates/themes/yeti/publishing/
    base_site.html                           învelișul paginii; începe de aici
    static_page.html, article_page.html,
    blog_index_page.html                     paginile suprascrise (restul cad pe șabloanele platformei)
static/themes/yeti/css/theme.css, fonts.css    stiluri; fonturile (Lora, Encode Sans Condensed, Noto Sans) sunt în static/themes/yeti/fonts/ (SIL OFL)
static/themes/yeti/img/logo.png              logo implicit (suprascris de cheia `logo`)
```

## Previzualizare locală

Din depozitul `volunhub`, cu `DEBUG` pornit: `python manage.py theme_dev /cale/către/acest/depozit`.
Apoi, pe pagina site-ului din VolunHub, cardul „Copii locale de teme” → „Previzualizează”. Doar tu vezi
previzualizarea; tema site-ului nu se schimbă. Se anulează cu aceeași comandă și `--remove`.

## O versiune nouă

1. Crește `version` din `theme.toml` (`MAJOR.MINOR.PATCH`); un număr folosit nu se refolosește.
2. Fă commit, apoi un tag cu același număr: `vX.Y.Z`.
3. Trimite tag-ul. VolunHub publică versiunea, iar site-urile care urmăresc tema trec la ea dacă toate paginile
   lor pot fi afișate.

Ghidul complet este în depozitul `volunhub`: `docs/themes/authoring.md`.
