Barnet UGIB Assistant – Cloudflare Worker migration patch

This patch adds the Cloudflare Worker backend while preserving the existing static site.
It intentionally handles BOTH paths:
  /.netlify/functions/ask-guidelines
  /api/ask-guidelines
so the current frontend can continue calling its old Netlify function URL without an HTML edit.

COPY THESE THREE FILES INTO THE ROOT OF THE EXISTING GITHUB REPOSITORY:
  worker.js
  wrangler.jsonc
  .assetsignore

IMPORTANT:
1. This is a patch, not a full copy of the website. Do not replace index.html, manifest, icons, or service-worker.js.
2. The PPI exception is explicitly labelled as a local addition requested for this tool, not NICE/BSG guidance. Obtain local clinical approval before clinical use.
3. The Worker uses env.OPENAI_API_KEY and optional env.OPENAI_MODEL.
4. Add OPENAI_API_KEY as a Worker Secret in Cloudflare. Never put the key in GitHub or in a source file.
5. Keep the current Netlify site until Cloudflare AI has been tested successfully.
6. Existing Wrangler deploy command can remain: npx wrangler deploy.
7. Existing AI model default is preserved as gpt-6.2-astra. If the API project does not have access to that model, set OPENAI_MODEL to a model enabled for that API project.

Cloudflare secret setup:
Workers & Pages > barnet-ugib-assistant > Settings > Variables and Secrets > Add
Name: OPENAI_API_KEY
Type: Secret
Value: paste your API key privately
Save, then redeploy the Worker.
