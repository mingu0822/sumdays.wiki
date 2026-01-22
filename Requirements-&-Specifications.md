## Document Revision History

| version | date | message |
|---|---|---|
| 1.0 | 2025-10-04 | initial |
| 1.1 | 2025-10-05 | added Competitive Landscape and Functional/Nonfunctional requirements |
| 1.2 | 2025-10-19 | added user story(5) and updated Competitive Landscape |
| 1.3 | 2025-11-26 | changed Landscape |
| 1.4 | 2025-11-30 | wireframe update |


## Project abstract

**Sumdays** is an AI-powered journaling application designed for individuals who find traditional diary keeping too effortful, helping them easily reflect on their day. The core feature allows users to record daily events as **fragmented memos** (text, photos, or voice). Unlike existing services that only record or edit, Sumdays uses AI to naturally **connect and reconstruct** these memos into a complete diary. Users can manually organize their day by using a **drag-and-drop** feature to combine sentences, intentionally prompting **self-reflection** before the AI polishes the text. Users can also choose to skip this manual procedure for automatic memo combination. The AI further differentiates the app by **1) learning the user’s unique writing style from past entries and photos**, **2) providing personalized feedback** (summaries, evaluations), and **3) sending timely reminders** to encourage continued journaling. Sumdays’ goal is to offer an integrated, convenient, and personalized experience that helps users maintain self-reflection with both autonomy and convenience.

## Customers

### General Audience

Sumdays targets 
- <U>Those who feel keeping a diary is too much effort</U>:
This is the primary pain point Sumdays addresses by accepting fragmented, multi-modal memos (text, photo, voice) instead of demanding long-form entries.

- <U>Those who want an easy way to look back on their day</U>:
The automatic reconstruction of memos into a complete diary and the weekly/monthly summary features address directly to this need.

### Specific Customer types

These are users who would benefit most from Sumdays' differentiated AI-powered features, highlighting unique use cases beyond simple memo-taking.

- <U>Users Who Value Personal Style and Authenticity:</U>
    Individuals who want their digital diary to genuinely reflect their voice. The AI learns and reflects the user’s unique writing style by analyzing past diaries and photos.
- <U>Reflective Users Seeking for Deeper Insight:</U> 
    Users interested in self-reflection and personal growth. The app is ideal for them because it extracts emotions and events from completed diaries to provide personalized feedback and overall evaluations.
- <U>Users Who Need Gentle Nudges to Maintain Habits:</U>
    People who often start journaling but struggle to keep the habit. Sumdays addresses this by learning from multiple entries to deliver timely reminders and request memo entries, naturally encouraging continuity.

## Competitive Landscape

|  | 하루콩 | Daylio | 마이모리 | **Sumdays** |
|---|---|---|---|---|
| Voice Input/Recording | X | O | X | O |
| Diary Reconstruction from Fragmented Memos | X | △ | O | O |
| AI Diary Generation | X | X | O | O |
| Provision of Various Diary Styles | X | X | X | O |
| AI Extraction and Generation of Personal Journaling Style | X | X | X | O |
| Daily and Weekly Summaries | O | O | O | O |
| Emotion Extraction | X | X | O | O |
| Emotion Statistics/Metrics | O | O | O | O |
| Direct Input Reminders (Reminders allowing immediate entry from the notification bar) | X | X | X | O |

---

## Functional Requirements

### User Stories

1. Recording a Memo  
As a user who wants to capture important moments throughout the day,
I want to quickly create memos using text or voice,
so that user can easily record thoughts and events before I forget them.
  
| Given | When | Then |
|---|---|---|
| The user has entered the memo creation view. | The user provides valid text and confirms submission. | A new memo is created and added to the user’s memo collection. |
| The memo creation view is active. | The user attempts to submit without entering any content. | The system blocks the submission and displays a message requesting memo content. |
| The user initiates voice input for memo creation. | The user records audio and confirms the action. | The system processes the recording, shows a temporary indicator, and converts the recognized speech into a memo. |
| Voice memo creation relies on network-based recognition. | The user completes a recording but network conditions prevent transcription. | The system removes the temporary indicator and displays a message indicating that speech recognition could not be completed. |


2. Merge Memo  
As a user who writes multiple memos a day,
I want them to be automatically combined into a single diary entry,
so that I can review my entire day as a diray and feedback  

| Given | When | Then |
|---|---|---|
| The user has created multiple memos | The user taps the central Sum button. | The system transitions to the merge interface. |
| The merge interface is active with draggable memo items. | The user drops one memo on top of another. | The system merges the two memos and displays the combined content. |
| The merge interface is active with draggable memo items. | The user attempts a merge during unstable or unavailable connection. | The system cancels the merge and restores both memos to their original state while notifying the user of the failure. |
| A merge action has been completed. | The user taps undo button. | The system restores the memo state to before the merge. |
| The user prefers not to perform additional manual merges and wants to proceed quickly. | The user taps the Skip button. | The system navigates to the diary view, where the merged result and AI-generated feedback are displayed. |


3. Edit diary  
As a user who wants to refine my daily record,
I want to edit my existing diary and manage attached photos,
so that I can keep my entries accurate and receive updated AI feedback that reflects my changes  

| Given | When | Then |
|---|---|---|
| The user is viewing an existing diary entry. | The user makes edits to the diary content. | The updated content is reflected immediately. |
| The user finishes editing. | The user confirms saving the changes. | The system optionally updates AI feedback based on the edited content. |
| The user manages attached photos. | The user adds or removes a photo. | The photo list updates to reflect the change. |


4. View Diary   
As a user who wants to revisit past memories,
I want to select a specific date from the calendar and view its diary entry,
so that I can easily reflect on previous experiences and emotions.  

| Given | When | Then |
|---|---|---|
| The user is accessing the calendar interface. | The user selects a date. | The system displays the diary entry for that date, if available. |
| A date has no diary entry. | The user selects the empty date. | The system informs the user and guides them to create a new diary entry. |
| The user navigates across months. | The user changes the visible month. | The calendar updates to the selected month. |


5. Customize Diary Style  
As a user who values personalization,
I want to customize the  diary style of my diary,
so that reading and maintaining my diary feels more enjoyable and emotionally aligned.  

| Given | When | Then |
|---|---|---|
| The user is personalizing diary style. | The user selects a specific diary style. | The chosen style becomes active for future diary entries. |
| The user wants to create a new custom style. | The user provides required text/images and runs style extraction. | A new style is generated and added to the style list. |
| The user wants to create a new custom style. | The user submits fewer than the required items. | The system prevents extraction and provides guidance. |


6. Backup & Synchronization  
As a user who wants my diary data to be safely preserved,
I want all my memos, diary entries, photos, and personalized styles to be automatically backed up to a server,
so that I can restore my content anytime I reinstall the app or log in on a new device  

| Given | When | Then |
|---|---|---|
| The user wants to preserve diary data. | A backup operation is triggered, either manually by the user or automatically by the system. | The system uploads the latest data to the server. |
| The user logs in on a new device. | The system loads the user’s stored data. | The user data appear restored. |
| Incorrect credentials are provided. | The user attempts to log in. | The system displays an authentication error. |


7. Statistics  
As a user who wants to understand my weekly summary and writing habits over time,
I want to review weekly  diary statistics
so that I can reflect on my progress, gain motivation to continue writing, and better understand myself."  

| Given | When | Then |
|---|---|---| 
| The user wants to review weekly diary statistics. | The user opens the statistics section. | Weekly diary summaries and metrics are displayed. |
| The statistics section contains data for several weeks. | The user navigates to another week. | The view refreshes to show metrics for the newly selected week. |

---

## Nonfunctional Requirements

- **Security**: Customers data will not be accessible to third-parties without customers consent.
- **Latency**: All data loading must happen in no more than 1 second. It must take no more than 2 sec to merge two memos, and no more than 4 secs to create a diary at once.
- **Compatibility**: The application must operate reliably on all Android devices running API level 24 (Nougat) or higher.
---

## UI Wireframe

<img width="945" height="720" alt="wireframe" src="https://github.com/user-attachments/assets/74d22198-f7e9-48bb-bb58-879f2112278d" />
