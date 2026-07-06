# Intelligo Clarity Workspace: Validation Tool Mockup

This repository contains a high-fidelity, interactive prototype demonstrating the **Structure and Format Validation Tool** designed for the Intelligo Clarity analyst workspace. 

The mockup is built directly on top of the **actual, native pre-rendered DOM** of the Intelligo Clarity application for the profile of **Michael David Borden**. It showcases how validation rules can be integrated inline without layout shifts or vertical scrolling elongation.

## 🚀 Key Features

* **Zero-Shift Inline Highlights:** Fields with formatting issues (phone numbers on the **Personal** tab) or spelling discrepancies (company names on the **Legal** tab) are highlighted inline.
* **Non-Invasive Popovers:** Clicking on an issue opens a floating popover directly next to the field with one-click actions: `[Fix]`, `[Ignore]`, and `[Flag False]`.
* **Floating Scrollbar Ticks:** Color-coded ticks float directly on top of the native scrollbar to pinpoint issues on long scrollable pages without taking up horizontal layout space.
* **Floating Navigation Pill:** A small overlay in the bottom-right corner displays the current issue counter and allows analysts to cycle through and center highlighted issues.
* **Pre-Submission Guard:** The `Submit Report` button is dynamically disabled if there are outstanding critical validation issues (e.g., missing area codes). Once resolved, the button unlocks to allow submission.

---

## 💻 How to Run Locally

Since the prototype is self-contained:
1. Clone this repository:
   ```bash
   git clone https://github.com/PiniMatz/IntelligoMockup.git
   ```
2. Double-click the `index.html` file to open it in any web browser.

---

## 🌐 Deploying to GitHub Pages (For Online Playable Link)

To make `https://pinimatz.github.io/IntelligoMockup/` active:

1. Go to your repository page on GitHub: `https://github.com/PiniMatz/IntelligoMockup`
2. Click on the **Settings** tab (the gear icon at the top).
3. In the left-hand sidebar, click on **Pages** (under the "Code and automation" section).
4. Under **Build and deployment**:
   * Set **Source** to `Deploy from a branch`.
   * Under **Branch**, select `master` from the dropdown and set the folder to `/ (root)`.
5. Click **Save**.

*Within 1–2 minutes, GitHub will build the site, and the link `https://pinimatz.github.io/IntelligoMockup/` will go live!*
