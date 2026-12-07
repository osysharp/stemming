# Osysharp.Stemming — changes

## 1.0.0
- Grouped into classes (`osy restructure`): the per-language stemmers and their helpers are private members of `Stemmer`.
  `Stem`, `StemText`, `WordsOf` and `Knows` are unchanged.
- No longer public, so a project cannot call them: `BaseLanguage(…)`, `Cut(…)`, `DanishConsonantPair(…)`, `LongestIn(…)`,
  `RegionOne(…)`, `StemArabic(…)`, `StemDanish(…)`, `StemEnglish(…)`, `StemNorwegian(…)`, `StemSwedish(…)`. No project called them.
- A project moves when it bumps the kit: `use Osysharp.Stemming@1;`.
