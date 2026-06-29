# Agent A SEO Tools (WordPress-plugin)

Dette er **ferdig innhold for repoet `k-r-i-s-h/agent-a-seo-tools`**. Kopier hele denne
mappa sin innhold til roten av det repoet, så er det klart for release.

## Innhold (= repo-roten i agent-a-seo-tools)
- `rank-math-api-manager.php` — selve pluginen (v1.1.2). **Behold filnavnet.**
- `.github/workflows/release.yml` — bygger og publiserer release på tag.
- `.gitattributes` — holder dev-filer ute av plugin-zip-en.

## Release
```
git tag v1.1.2
git push origin v1.1.2
```
Workflowen bygger `rank-math-api-manager.zip` (med mappa `rank-math-api-manager/` inni) og
publiserer release `v1.1.2` med zip-en som vedlegg — nøyaktig det pluginens auto-updater krever.

## Merk om kilde / drift
`rank-math-api-manager.php` her er en **snapshot** av den kanoniske fila i monorepoet `agent-a`:
`client/public/plugins/rank-math-api-manager/rank-math-api-manager.php`.
De to skal være byte-identiske. Ved fremtidige endringer: oppdater én, kopier til den andre.
Verifiser: `diff` de to filene (skal være tomt).

> Visningsnavn = «Agent A SEO Tools», men mappe/slug + zip-navn forblir `rank-math-api-manager`
> av hensyn til WordPress-oppdatering (endring = ny plugin = manuell reinstall på hver side).
