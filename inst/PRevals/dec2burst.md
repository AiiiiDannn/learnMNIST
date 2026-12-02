# PR Summary — Dec 2, 2026 burst

A batch of ~15 PRs landed on 2026-12-02, apparently from a class assignment on
`learnMNIST`. Most add an independent analysis/visualization section to the
shared `.qmd` file rather than competing edits, so the main risk is merge
*order* (conflicts resolve as branches catch up) rather than conflicting
content.

## Merge conflicts (need manual resolution first)

| # | Title | Author | Size | Notes |
|---|---|---|---|---|
| 5 | "pull request" | sunyuzhe2097 | +14/-0 | No description, vague title |
| 6 | Add predicted probability boxplot for digit classification | JialingYuan02 | +11/-0 | Clear, useful addition |
| 8 | false positive predictions | Isleta-Chen | +51/-0, 4 files | Touches 4 files — check if some are stray/unneeded |
| 13 | Adding my exploration about K-means | Qinyu57 | +12/-0 | Cluster purity + centroid viz |
| 15 | highlight digit | AnqiaoCai | +12/-2 | Vague title, also deletes 2 lines — worth checking what |

## Clean, mergeable, substantive content

| # | Title | Author | Size |
|---|---|---|---|
| 1 | Exploaratory analysis: increase PC & K means | Leo-Zihan-Z | +29/-0 |
| 7 | Changed to 10 PCA components & added additional visualization | mguo2568 | +47/-0 |
| 9 | changed to 20PCs and checked misclassified results | ywang1504 | +3971/-2, 16 files — **suspiciously large, likely includes rendered/cache output** |
| 10 | Create mnist-error-analysis.qmd | tongtong24x | +142/-0, new file, well-described |
| 11 | Visualize average images for each digit | AiiiiDannn | +16/-0 |
| 12 | Analysis of how number of PCAs affect adjusted rand index and AUC | lynn1225 | +31/-0 |
| 14 | Show the PCs as images and the variance they explain | Monicaa718 | +27/-0 |
| 16 | Compare classification thresholds for digit 4 | EthanCHEN6 | +41/-0, well-described |

## Trivial / own

| # | Title | Author | Size | Notes |
|---|---|---|---|---|
| 3 | Update learnMNIST.qmd | ivvvvvvvy123 | +1/-0 | No description — check what it changes |
| 4 | Add testing section in learnMNIST.qmd | vjcitn (me) | +2/-0 | Own PR |

## Recommendation

1. **Merge now, no concerns**: #4 (mine), #11, #12, #14, #16, #10 — small,
   well-described, additive.
2. **Review before merging**: #9 (3971 additions / 16 files is suspicious —
   likely includes cached HTML/rendered output that shouldn't be committed)
   and #8 (4 files for a 51-line change).
3. **Check content, then merge**: #1, #7, #3 — no description, but diff is
   small.
4. **Resolve conflicts first** (likely just a rebase on latest `main`): #5,
   #6, #13, #15.

Next step: inspect the actual diffs for #9 and #8 (unusual file counts)
before deciding, then start merging the clean batch.
