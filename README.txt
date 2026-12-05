EPL RETIREMENT WATCH — ISOLATED iPHONE PUSH ACCEPTANCE

TEST-ONLY PACKAGE. Never upload this package to Cloudflare production.

1. Extract the ZIP. In the existing GitHub Pages TEST site's publishing directory, upload the epl-phone-test folder with its six files intact. Do not overwrite any existing EPL files. If the upload interface cannot upload a folder, create epl-phone-test/ and upload the six files inside it.
2. In Safari on the iPhone, visit the usual GitHub test site followed by /epl-phone-test/. Confirm the separate test page opens.
3. Share > Add to Home Screen. Launch the new EPL Push Test icon (do not remove or reinstall regular EPL).
4. Paste the single-use pairing code supplied in the chat (not included in this ZIP). Tap Prepare secure registration, then Enable test notifications, then Allow.
5. When the test app says REGISTERED, close the test app, tell ChatGPT registration passed, and keep the iPhone available for the separately initiated TEST push. No push is sent merely by registering.
6. When the test is finished, remove the EPL Push Test Home Screen app and delete only the epl-phone-test/ folder from the GitHub test repository. The Supabase branch will be deleted after acceptance tests and preservation of the reviewed implementation.

This test app uses its own service worker scope, manifest, branch-only API and VAPID key pair. It has no production login or access to production payroll or roster data. Tapping a notification verifies routing to the separate test page, not the production EPL Dashboard. The one-time pairing code is not saved in the package. Do not paste any production credentials into it.
