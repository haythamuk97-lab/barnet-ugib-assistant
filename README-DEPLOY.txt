ROYAL FREE LONDON – BARNET AUGIB CLINICAL ASSISTANT
AI GUIDELINES ASSISTANT DEPLOYMENT NOTES

This package contains:
- index.html: existing clinical assistant plus AI question panel shown below the generated management plan.
- netlify/functions/ask-guidelines.js: secure server-side function that calls the OpenAI Responses API and uses the local uploaded AUGIB Word draft plus BSG 2020 and NICE CG141 source extracts.
- netlify.toml: tells Netlify where the function is located.

IMPORTANT: The AI panel will not answer until the Netlify Function is deployed and an API key is configured.

1. Deploy the whole project using a Git-connected Netlify site or Netlify CLI. A static-only drag-and-drop deployment may publish the HTML but will not reliably build/deploy the serverless function.
2. In Netlify, open Site configuration / Project configuration > Environment variables.
3. Add OPENAI_API_KEY with your secret OpenAI API key. Never put the key in index.html or share it in chat.
4. Optional: add OPENAI_MODEL if your API project uses a different supported model. Default in the function is gpt-6.2-astra.
5. Trigger a new deployment after setting environment variables.

The assistant returns a very short answer with the source first and answer second. It is constrained to the supplied local draft, BSG AUGIB Care Bundle 2020 and NICE CG141 extracts. It should state when a source does not specify a dose or recommendation.

CLINICAL GOVERNANCE:
- The local Word document supplied for this build is a DRAFT bundle. Confirm the approved current Barnet/Royal Free guideline and antimicrobial policy before clinical use.
- BSG/NICE content is summarised in the function prompt; update it if the Trust-approved source versions change.
- Do not enter patient-identifiable information. The website sends only the structured case context currently collected by the form.
- This is a prototype and requires local clinical safety, information governance and governance approval before use with patients.


PWA additions
- App name: Barnet UGIB Assistant
- manifest.webmanifest, service-worker.js and /icons provide install metadata and icons.
- Deploy the complete project folder (not just index.html) so the Netlify Function remains available.
- After deployment, open the HTTPS site on Android Chrome and use Install App. On iPhone, use Safari > Share > Add to Home Screen.
- The service worker caches only the app shell; the AI endpoint is always network-only. AI chat does not work offline.
- This PWA package does not include an OpenAI API key. Configure OPENAI_API_KEY as a Netlify environment variable.
