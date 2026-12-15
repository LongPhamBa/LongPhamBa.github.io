# V2 local validation

| Check | Result | Evidence |
|---|---|---|
| Production | PASS | Hugo Extended 0.162.1, Go 1.27.5, Node 22.24.0 and pnpm 10.14.0. Frozen install kept the lockfile. Hugo generated 18 HTML files including 404, with base URL https://longphamba.github.io/. CI reads the same pin. |
| Search | PASS | Pagefind 1.5.2 indexed 17 pages. The search dialog returned Neural-AEGIS and SO101. Indexed text was checked directly in all 17 decompressed fragments. |
| Identity and content | PASS | Education, research membership, internship, CPA, two prizes and both scholarship semesters match the approved facts. Thirteen items use three groups, four featured. The CV is HTML only. |
| Privacy | PASS | Checked generated files, RSS, canonical and social metadata, sitemap, project sources, docs and ignored boundaries. One approved student email is retained for owner review. No personal document in the output. |
| Navigation and media | PASS | 349 internal href and src occurrences resolved, including fragment targets. All 18 external HTTP targets responded successfully after sequential retries for rate-limited links. The SO101 control reached both ends of the trace. |
| Rendering | PASS | Microsoft Edge, 17 routes × 1440, 1280, 768 and 390 CSS pixels × light and dark. No document overflow, missing images, missing image alternatives or browser errors in this matrix. Representative screenshots reviewed. |
| Appearance | PASS | Both native mesh colors match the Academic CV demo. The appearance control changed the theme both ways. Reduced motion stopped the pulse. |
| Layout and controls | PASS | Keyboard focus, mobile menu, 320 px reflow and 200% CSS zoom spot checks. A4 print produced one CV page. This was a basic accessibility check. |
| Public rollout | NOT TESTED | GitHub Actions, hosted site and email delivery remain untested. No physical phone, cross-browser or screen-reader testing. |

The install reported skipped optional watcher scripts. Live reload worked in the existing Hugo preview. The two MuJoCo images show initial model states only. Validation concerns the portfolio and does not certify the underlying projects.
