# SMART Patient App

A patient-facing SMART on FHIR app for GitHub Pages. The patient signs in against the SMART Health IT R4 sandbox. The app builds an International Patient Summary from that record and can create a SMART Health Link for it.

https://quantumbloorabbit.github.io/FHIR/

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Shows an International Patient Summary and can create a SMART Health Link. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions and how to sign in. |

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html` and sign in as a patient. The app opens `index.html` and shows the summary sections. **Create health link** encrypts the summary, hosts it on the public [SHL demo API](https://api.vaxx.link), and shows a QR code you can scan right away.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope includes `patient/Patient.read` plus the summary resources (AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation). The sandbox does not implement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope includes `patient/Patient.read` plus the summary resources (AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation). The sandbox does not implement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)

## Steps 
1.  Start with `health.html` 
2.  This allows the patient to connect the following resources such as his or her recent recorded glucose results, questions for his care team, which would link to a patient portal, education resources, order prescriptions, a specific caregiver portal, and patient goals.
3.  We can immediately connect to sandbox with 'sign in to view your result,' but the first page quickly identifies common issues for patients and caregivers and quickly connects them to resources.
5.  Select a patient name to connect to their record.

If a patient is at an office visit, then they can simply connect to the sandbox via the Sign in on the Patient Care Summary page

7.  A Patient Care Summary will populate and each tab builds upon the information
8.  Health Overview covers Diagnosis, Height, Weight, and BMI. This can help with tracking healthy weight loss. Visualizations are added to improve tracking
9.  The Dashboard covers Hemoglobin A1c and recent lipid panels.
10. Recent Results adds glucose and blood pressure, but provides the most recent results
11. The BMI tab connects adult patients for further tracking.
12. Finally, the Social History tabs helps us identify barriers, preventing glucose management, treatment, and care.

## Requirement 1: Working app and clear purpose

**Who it is for:** Patients with diabetes and caregivers who want to monitor their care and find actionable insights.

**Problem:** helping patients and caregivers identify resources for diabetes. The strength of this application starts before entering their information by connecting them to resources such as education or pharmacy needs.

**What the user can do:**

- See visualized trends for their Hemoglobin A1c, total cholesterol, height, weight, BMI, and Fasting Blood Sugar
- Separate information into tabs such as Health overview, Dashboard, Recent results, BMI calculator, and Social History
- Open any patient's record related to diabetes: Diagnosis, Glucose Trends, and Weight, and Lipid Panels
  
**Changes from the starter app:** the starter was a patient standalone app that showed one signed-in patient's demographics, then observations and a health link. This version switches focus on lab values and measurements related to diabetes. A page was also added within the Health check link 'health.html' to provide caregivers and patients support for common questions and problems. It attempts to minimize delays in retrieving resources.

## Requirement 2: FHIR data retrieval and use

**Sandbox:** `https://launch.smarthealthit.org/v/r4/sim/…/fhir` (FHIR R4, synthetic data).

Redirected to `index.html` 

| Resource | Requests (all GET) | Used for |
| --- | --- | --- |
| Patient | `resourceType" : "Patient", // from Resource: id, meta, implicitRules, and language// from DomainResource: text, contained, extension, and modifierExtension` | Demographic record|
| Condition | `resourceType" : "Condition", // from Resource: id, meta, implicitRules, and language` | Condition record |
| Observation | `"resourceType" : "Observation", // from Resource: id, meta, implicitRules, and language// from DomainResource: text, contained, extension, and modifierExtension"identifier"` | Record section (labs and vitals) |

Other resources are requested such as allergy tolerance, medication request, and immunization, but are not need for this application

Resources locate value set `["8480-6", "8462-4", "2085-9", "13457-7", "2093-3", "2571-8"]` and read '("code", requestedObservationCodes.map(function (code) { return "http://loinc.org|" + code; }).join(","))'.

**How the resources relate:** every clinical resource displayed points to the observation resource, or the LOINC code. This pulls from the recorded section such as labs and vitals

**Code:** all requests are in `index.html`: `return codeMatches(observation.code, [code]),  function renderAnthropometrics(observations) {
      var height = latestForCode(observations, "8302-2");
      var weight = latestForCode(observations, "29463-7");
      var bmi = latestForCode(observations, "39156-5");
      var heightQuantity = height && height.valueQuantity;
      var weightQuantity = weight && weight.valueQuantity;
      var bmiQuantity = bmi && bmi.valueQuantity;
      var bmiText = bmiQuantity && bmiQuantity.value != null ? quantityText(bmiQuantity) + " (recorded)" : calculatedBmi(heightQuantity, weightQuantity)` loads the observation record for each tab.

## Requirement 3: SMART workflow and settings

Library: `"https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js"', loaded within 'launch.html'

| Component | In this app |
| --- | --- |
| Launch type | **Standalone**, started by the user opening `launch.html`. The sandbox launch type is `2` (provider standalone), encoded in the `launchOptions` list. There is **no launch context**: the app does not request `launch/patient`, so no patient is selected at sign-in and a dropdown lists 10 patients |
| FHIR server base URL (`iss`) | `sandboxIss`, built as `https://launch.smarthealthit.org/v/r4/sim/{encoded launchOptions}/fhir`. `authorize()` reads `{iss}/.well-known/smart-configuration` to find the authorization and token endpoints. |
| Client ID | `my_web_app`: identifies the application to the authorization server. It is public, not a secret. The app is a public client with **no client secret**; Proof Key for Code Exchange protects the code exchange instead. An access token is different again: a temporary credential issued after sign-in. `FHIR.oauth2.authorize({`|
| Scopes | `openid fhirUser` returns an ID token naming the signed-in user. `user/Patient.read`, `user/Condition.read`, `user/AllergyIntolerance.read`, `user/MedicationRequest.read`, `user/Immunization.read` and `user/Observation.read` allow reading those resources for any patient the user may see; each is needed by a filter, a count or a record section. All are read-only. The server may grant fewer scopes than requested; requests outside the granted scopes fail with 401/403 and the app shows a plain-language message. |
| Redirect URI | `index.html`, resolved by the library to `https://quantumbloorabbit.github.io/FHIR/`. The authorization server sends the browser here with the authorization code; it must match the app's registered redirect so codes are only delivered to the application. |
| Starting authorization | `launch.html` calls `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })`. The library performs discovery, creates the PKCE `code_verifier` and `code_challenge` and a `state` value, saves them in `sessionStorage`, and redirects the browser to the authorization endpoint. |
| Completing authorization | `index.html` calls `FHIR.oauth2.ready()`. It checks `state`, sends the authorization code and `code_verifier` to the token endpoint, receives the access token, and returns a `client`. Every `client.request()` then sends `Authorization: Bearer {access token}` to the FHIR server. |

Flow: `launch.html` or `health.html` → sandbox login and approval → redirect to `index.html?code=…&state=…` → code exchanged for an access token → FHIR requests with the token.

Requirement 4: Accurate and understandable information

- Labels are written for patients within the patient care summary: name, gender, birth dath, and age
- Dates show as `YYYY-MM-DD`.
- Missing values show **"Not recorded"**. An empty record section says, for example, *"No social history note is recorded for this patient.".
- -Health overview shows recent recorded trends with visualizations and display diagnoses if applicable
- Health dashboard shows recent observation results and formatted within two decimal places
- BMI calculator engages further action from patients with observation results and send you to a supplemental website
- 

## Requirement 5: Responsible development
- **Synthetic data:** the app connects only to the SMART Health IT sandbox. It does not use real patient data
- **Secret protection:** the repository contains no passwords, tokens or client secrets. The app is a public client. The access token exists only in the browser tab's `sessionStorage` (managed by `fhirclient.js`). There is never written to the repository or exported files, and is cleared by **Sign out**. The Health Link's decryption key is generated in the browser and kept in the part of the link after `#`, which browsers do not send to servers.
- **Limitations:** read-only (no create, update or delete); sandbox and synthetic data only; the Health Link uses the public demonstration server `api.vaxx.link` (a real deployment would host its own encrypted files, with a passcode and expiry)

## Requirement 6: Kill The Clipboard
Optional and Not Applicable

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Access to FHIR resources. Starts provider standalone sign-in with `FHIR.oauth2.authorize()`. |
| `index.html` | Redirect target and the whole application: health overview, dashboards, recent results, and social history. |
| `health.html` | Health check with helpful links |
| `prompts/` | The AI prompts used to build each version. |
