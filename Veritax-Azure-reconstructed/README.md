# Veritax — reconstructed prototype
Not an exact backup. Live website DNS was inaccessible during reconstruction. Original styling, backend, login, eligibility rules and features are not verified or restored. This version is public if deployed without access controls; do not enter confidential data. All calculations are illustrative.

Local: `python3 -m http.server 8080 --directory public` then open http://localhost:8080.

Azure Static Web Apps: upload this extracted folder to a private GitHub repository. Create a Static Web App in Azure, select the repository, choose Custom, app location `/public`, leave API and output locations blank, and set skip_app_build: true in the generated GitHub Actions deployment step. Alternatively install the Static Web Apps CLI and run `swa deploy ./public --env production --deployment-token YOUR_TOKEN` using the deployment token from your Azure resource. Keep tokens private. Configure access controls before sharing; request agency IT approval.
