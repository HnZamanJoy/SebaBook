# SebaBook

SebaBook is a single-page, browser-based prototype of a clinic appointment and patient-records portal. It is published as a **public demo**, not as a real healthcare service.

> **Safety and privacy:** This demo has no server, secure authentication, access control, or encrypted storage. Its sample PIN is `1234`, and app data is saved in browser `localStorage`. Anyone using the same browser profile can access that data. Use fictional details only. Do not enter real patient, medical, or payment information.

## Try the demo

- Open `index.html` in a browser, or use the GitHub Pages site after deployment.
- Sign in as a patient, doctor, or hospital admin with the demo PIN `1234`.
- Sample accounts and records are fictional and exist only to demonstrate the interface.
- Changes stay in the current browser and are not shared with other visitors.
- Use **Admin > Clinic & Data > Load Sample Demo Data** to restore the sample state.

## Included features

- Patient, doctor, and clinic-admin demo views
- Doctor search, appointment scheduling, visit status, and payment-recording flows
- Sample patient profiles, medical-record views, and printable slips
- CSV exports, local JSON backups, and theme/text-size controls
- Responsive layout with light/dark themes

All workflows are simulated locally. The app does not send appointment requests, process payments, deliver SMS messages, or securely manage clinical records.

## Run locally

No build step or package installation is required. Open `index.html` directly, or serve this folder with any static-file server.

## Publish with GitHub Pages

The workflow in `.github/workflows/pages.yml` deploys the repository root to GitHub Pages whenever a commit is pushed to `main`, and can also be started manually from the Actions tab.

1. In the GitHub repository, open **Settings > Pages** and select **GitHub Actions** as the build and deployment source if it is not already selected.
2. Push the project to the `main` branch, or run the **Deploy SebaBook demo to GitHub Pages** workflow from the Actions tab.
3. Wait for the workflow to complete. GitHub Pages will show the public URL under **Settings > Pages**.

If the first push happened before selecting **GitHub Actions**, open the workflow under **Actions** and run it manually after changing the setting.

## Before any real-world use

This static demo is not suitable for a clinic or real patient data. A production system would need a secure backend, real authentication and authorization, protected storage and transport, backups, audit controls, and an appropriate privacy and compliance review. Do not treat this repository or its demo records as a deployable clinical system.
