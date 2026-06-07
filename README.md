# TALO Performance Scoreboard WebApp V2

This version uses the new TALO performance score method:

- Safety Line amount = 80% score
- 100% Target amount = 100% score
- Above target becomes 100%+, 120%+, 140%+

Default:
- Safety Line = RM80,000
- 100% Target = RM96,000
- Weekly off day = Tuesday

## Score formula

If sales is below safety:
Score = Sales / Safety Amount × 80

If sales is between safety and target:
Score = 80 + ((Sales - Safety Amount) / (Target Amount - Safety Amount) × 20)

If sales is above target:
Score = Sales / Target Amount × 100

## Publish on GitHub Pages

1. Create GitHub repository.
2. Upload index.html, style.css, app.js, README.md.
3. Settings > Pages.
4. Deploy from branch > main > root.
5. Open the GitHub Pages link.
