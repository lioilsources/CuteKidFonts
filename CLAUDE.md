# CuteKidFonts

## Účel
Sdílený Flutter balíček dětské typografie (`cute_kid_fonts`): bundlované OFL fonty s plnou češtinou, vrstvený „bubble“ efekt, pojmenované palety a role textu. Samostatný balíček `cute_kid_fonts_flame` (v `packages/`) přidává Flame. Používají ho dětské appky (SwypeKids, Kiran, Lexify…) přes git závislost s tagem.

## Build a test
```
flutter pub get
flutter analyze && flutter test                      # jádro (gate před pushem)
cd packages/cute_kid_fonts_flame && flutter pub get && flutter test   # Flame balíček
dart run tool/gen_coverage.dart                      # po změně fontů; coverage_test hlídá zastaralou tabulku
flutter test --update-goldens                        # jen po vědomé změně vzhledu; zkontroluj diff PNG
cd example && flutter run                            # galerie rolí a palet
```
Verze a tag: `pubspec.yaml` + `CHANGELOG.md` (tag `vX.Y.Z`, appky ho pinují přes `ref:`).

## Mapa
- `lib/` — jádro: `bubble_text.dart` + `bubble_painter.dart` (vrstvy), `roles.dart`, `palette.dart`, `theme.dart`, `text_theme.dart` (Material), `key_label.dart`, `rasterize.dart`, `coverage.g.dart` (generované)
- `lib/cute_kid_fonts_testing.dart` — `loadKidFonts()` pro testy appek (skutečné glyfy místo Ahem)
- `packages/cute_kid_fonts_flame/` — `KidTextPaint`, `KidBubbleComponent`; re-exportuje jádro
- `fonts/` — DynaPuff, Baloo 2, Nunito, Grandstander Italic (variable TTF + OFL licence)
- `tool/` — čtečka cmap a generátor tabulky pokrytí; `test/` včetně goldenů; `example/` galerie a screenshoty
- `Prompts/00-CUTEKIDFONTS_PLAN.md` — původní plán

## Invarianty
- Flame se do jádra nevrací: hry závisí jen na `cute_kid_fonts_flame`, nikdy zároveň na jádru (konflikt git ref).
- Fonty jsou jen OFL a bundlované (žádné `google_fonts`, offline, deterministické buildy); každý musí projít diakritickým testem.
- `KidTextTheme.apply` nenastavuje `fontVariations`, váhu řídí `fontWeight` (viz CHANGELOG 0.2.1); role styly pro `BubbleText` mají variaci explicitně.
- Appky nezadávají hex barvy, jen `KidPalette`.
- Změna veřejného API nebo fontů = nová verze, CHANGELOG a tag; appky se aktualizují samy.

## Kam dál
`README.md`, `CHANGELOG.md`, `Prompts/00-CUTEKIDFONTS_PLAN.md`
