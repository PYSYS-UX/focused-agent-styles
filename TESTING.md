# Testing and Release Status

## Unreleased

- **Reviewed in conversation:** The owner approved a Decide example that opened with the style heading and explained the assumption that would change the recommendation.
- **Still to verify in fresh chats:** A one-line Direct reply has a heading but no invented assumption. A web-informed reply ends with links to the pages used; a reply that uses no web pages omits the Sources section.
- **Scope:** The host installation guide is based on vendor documentation, not live tests on every platform. A heading alone does not prove the host loaded the skill.

### ChatGPT for Excel smoke test

**Status:** Not run for this skill. Use a blank or disposable workbook and record the test date, Excel surface (desktop or web), and workspace plan, without account or workbook details.

- [ ] **Upload:** Record what file or archive layout ChatGPT on the web accepts and whether the skill becomes available there.
- [ ] **Find and select:** In a fresh Excel sidebar chat in the same workspace, record whether **Focused Agent Styles** appears under **+ → Skills** and can be selected. If it doesn’t appear, don’t count a style heading as proof of installation.
- [ ] **Check both styles:** After selecting the skill, ask **“What is a README? Don’t change the workbook.”** Expect **🎯 Direct**. Then ask **“Use 🧪 Review. Review the headings in this test sheet. Don’t change the workbook.”** Expect **🧪 Review**, with the verdict first. Confirm the workbook remains unchanged.

## Version 1.0.0

The project owner confirmed that all eight response styles were tested in real Hermes conversations and approved for general use.

This release decision records approval; it does not claim a specific count of prompts, sessions, or benchmark scores that was not retained in the repository.

## Revision policy

1. Capture a concrete failure or improvement opportunity from real use.
2. Update the smallest relevant style rule or example.
3. Re-test that changed behavior in a real conversation.
4. Record the result in the change that releases it.

Keep the eight style names and emojis stable unless the project owner deliberately changes them.