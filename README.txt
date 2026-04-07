eMANDEVAL Future commercial interface refresh (v2.2.0)

Files included
- index.html
- styles.css
- script.js
- technical-appendix.html

What changed
- Refined the interface into a more commercial, publication-ready dashboard style.
- Removed em dash and long dash characters across the interface, appendix and user-facing copy.
- Replaced placeholder dash marks with clearer empty states such as "Pending" and "Not set".
- Tightened visual hierarchy, card design, tab navigation, spacing, table treatment and footer polish.
- Preserved the existing decision logic, scenario workflow and export behaviour.
- Kept the policy question guidance, uncertainty controls and pinned scenario dashboard active.

Important note
- The package uses a WHO-inspired colour palette and layout language only.
- No WHO emblem, logo or endorsement statement has been added.

Deployment
1. Replace the existing files in your GitHub Pages repository with these files.
2. Commit and push to GitHub.
3. Refresh the deployed page and clear browser cache if the old stylesheet is still shown.

Checks completed
- JavaScript syntax checked with Node.
- HTML files parsed successfully after modification.
- User-facing dash characters were searched and removed.
- DOM IDs expected by the JavaScript were reviewed and aligned with the updated HTML.

External dependency
- Chart rendering still relies on the existing Chart.js CDN reference in index.html.
