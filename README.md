# SMART Patient App

A patient-facing SMART on FHIR app for GitHub Pages. The patient signs in against the SMART Health IT R4 sandbox. The app builds an International Patient Summary from that record and can create a SMART Health Link for it.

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

## Steps 
1.  Start with `health.html` 
2.  This allows the patient to connect the following resources such as his or her recent recorded glucose results, questions for his care team, which would link to a patient portal, education resources, order prescriptions, a specific caregiver portal, and patient goals.
3.  We can immediately connect to sandbox with 'sign in to view your result,' but the first page quickly identifies common issues for patients and caregivers and quickly connects them to resources.
5.  Select a patient name to connect to their record.

If a patient is at an office visit, then they can simply connect to the sandbox via the Sign in on the Patient Care Summary page

7.  A Patient Care Summary will populate and each tab builds upon the information
8.  Health Overview overs Diagnosis, Height, Weight, and BMI. This can help with tracking healthy weight loss. Visualizations are added to improve tracking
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
| Patient | `patient/Patient.read` | Demographic record|
| Condition | `patient/Condition.read` | Condition record |
| Observation | `patient/Observation.read` | Record section (labs and vitals) |

Counts use `["8480-6", "8462-4", "2085-9", "13457-7", "2093-3", "2571-8"]` and read '("code", requestedObservationCodes.map(function (code) { return "http://loinc.org|" + code; }).join(","))'.

**How the resources relate:** every clinical resource displayed points to the observation resource, or the LOINC code. This pulls from the recorded section such as labs and vitals

**Code:** all requests are in `index.html`: `return codeMatches(observation.code, [code]),  function renderAnthropometrics(observations) {
      var height = latestForCode(observations, "8302-2");
      var weight = latestForCode(observations, "29463-7");
      var bmi = latestForCode(observations, "39156-5");
      var heightQuantity = height && height.valueQuantity;
      var weightQuantity = weight && weight.valueQuantity;
      var bmiQuantity = bmi && bmi.valueQuantity;
      var bmiText = bmiQuantity && bmiQuantity.value != null ? quantityText(bmiQuantity) + " (recorded)" : calculatedBmi(heightQuantity, weightQuantity)` loads the observation record for each tab.
