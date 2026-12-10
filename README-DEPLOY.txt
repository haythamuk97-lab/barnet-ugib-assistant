BARNET GI BLEED ASSISTANT — DEVELOPMENT BUILD 0.3

Includes combined UGIB/LGIB dashboard; existing UGIB assessment and AI assistant; UGIB antithrombotic guidance table popup; updated user-supplied LGIB outcomes; LGIB anticoagulation image popup; PWA files.

AI: Existing /.netlify/functions/ask-guidelines endpoint and OPENAI_API_KEY environment-variable approach are preserved. The backend remains UGIB-specific; LGIB AI is not enabled in this build. Do not remove the existing function or expose API keys in client files.

Deploy the whole folder to Netlify after review. This is a development prototype, not an approved clinical device. Obtain local clinical governance and clinical safety approval before patient-care use. Verify LGIB scoring boundaries, local referrals, timings, medication and transfusion advice against current controlled Trust guidance. Do not enter patient-identifiable information.


v0.5 updates: LGIB AI form now calls the same /.netlify/functions/ask-guidelines endpoint as UGIB and sends LGIB assessment context. The existing backend file and its UGIB-specific prompt are preserved unchanged; update/generalise it before relying on it for LGIB-specific answers. Transfusion guidance is now shown in a modal button in both pathways. The LGIB source note is placed beneath the LGIB AI box.
