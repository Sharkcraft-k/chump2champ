# Implementation Plan - Single File Web App

## Goal Description
Build a "No-Install" version of the training app that runs directly in the browser. It will feature session tracking, specific times/locations, and a "No Go" accountability feature.

## User Review Required
> [!NOTE]
> **Tech Stack**: Single HTML file containing CSS and JS. This ensures it works on your computer and tablet immediately without needing to install Node.js.

## Proposed Changes

### [NEW] [training_app.html](file:///C:/Users/kato/.gemini/antigravity/playground/emerald-photosphere/training_app.html)

#### **1. Data Structure**
The app will have a hardcoded schedule object expanded with `time` and `location`.
```javascript
const schedule = {
  Monday: {
    AM: { task: "15' Ball Mastery", time: "06:30", location: "Bedroom/Garage" },
    PM: { task: "Recovery & Tech", time: "18:00", location: "Backyard" }
  },
  // ...
}
```

#### **2. The "No Go" Button (Accountability)**
- **UI**: A red button labeled "I'm Skipping".
- **Logic**: 
    1. Clicking it triggers a modal: *"The competition is training right now. Are you sure?"*
    2. If confirmed: 
        - Logs a "Missed Session" in LocalStorage.
        - Resets "Streak" to 0.
        - Shows a notification: *"Coach: Disappointing. See you tomorrow."*

#### **3. Notifications**
- Use the Browser's `Notification` API (if allowed) to send a system alert when the "No Go" button is clicked, reinforcing the message even if the browser is minimized.

#### **4. Gamification**
- Simple XP system stored in your browser.

## Verification Plan
- **Open File**: Double click `training_app.html` to run.
- **Test Schedule**: Verify correct day/time shows up.
- **Test "No Go"**: Click the button -> Confirm -> Verify Streak resets to 0.
