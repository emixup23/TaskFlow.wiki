# Features

A functional tour of TaskFlow's modules, based on the component set in `src/components/`.

## Task & Workflow Management

- **Kanban Board** (`KanbanBoard.tsx`) — the primary task board view.
- **Table View** (`TableView.tsx`) and **Timeline View** (`TimelineView.tsx`) — alternate ways to browse tasks.
- **Daily Tasks View** (`DailyTasksView.tsx`) — a focused, day-scoped task list.
- **Create Task Modal** (`CreateTaskModal.tsx`) and **Admin Batch Task Creator** (`AdminBatchTaskCreator.tsx`) — single and bulk task creation.
- **Task Detail Modal** (`TaskDetailModal.tsx`), **Task Card** (`TaskCard.tsx`) — task inspection and display.
- **Filter Bar** (`FilterBar.tsx`) and **Tag Badge** (`TagBadge.tsx`) — filtering and tagging tasks.
- **Status Manager Modal** (`StatusManagerModal.tsx`) — customizing workflow statuses/stages.
- **Project Modal** (`ProjectModal.tsx`) — project-level grouping of tasks.

## Gamification

- **XP progression** with level-up celebrations (`LevelUpModal.tsx`, `FloatingXpToast.tsx`) and confetti effects (via `canvas-confetti`).
- **Adventure Path Tab** (`AdventurePathTab.tsx`) and a dedicated `components/adventure/` subdirectory — a fantasy-themed progression track layered on top of XP.
- **Kudos** — peer-to-peer recognition via `KudosModal.tsx`.
- **Rewards Modal** (`RewardsModal.tsx`) — redeeming or viewing earned rewards.
- **Gamification View & Header Pill** (`GamificationView.tsx`, `GamificationHeaderPill.tsx`) — the main gamification dashboard and an always-visible status pill.

## Team Collaboration

- **Chat** — `ChatView.tsx`, with a `components/chat/` subdirectory, `MessengerComments.tsx` for threaded comments, `CreateChannelModal.tsx` for channels, and `NewDirectMessageModal.tsx` for DMs.
- **Meetings** — `MeetingsView.tsx` and `CreateMeetingModal.tsx` for scheduling, `MeetingDetailModal.tsx` for viewing details.
- **Notifications** — `NotificationDropdown.tsx` and `NotificationBannerToast.tsx`, backed by a generic `ToastContainer.tsx`.

## Admin & Governance

- **Role-Based Access Control (RBAC)** — `ProtectedRoute.tsx` gates views by permission; `AccessDeniedView.tsx` and `AccessManagerView.tsx` manage the access layer.
- **User Management** — `UserManagementView.tsx` and `UserManagementModal.tsx` for administering accounts and roles; `UserProfileModal.tsx` and `UserAvatar.tsx` for individual profiles.
- **Audit Logs** — `AuditLogView.tsx` gives a traceable history of platform actions.
- **Admin Dashboard** — `AdminDashboard.tsx` with **Metrics Strip** (`MetricsStrip.tsx`) and D3-powered analytics.
- **Backup/Restore** — `BackupRestoreView.tsx`.
- **Demo Data Cleanup** — `RemoveDemoDataModal.tsx`, for clearing seeded/demo content before real use.
- **Relationship Graph View** — `RelationshipGraphView.tsx`, a D3-driven visualization (likely mapping users, tasks, or org relationships).
- **Ticket System** — `TicketSystemView.tsx`, a lightweight helpdesk/ticketing module.
- **Form Builder** — `FormBuilderView.tsx` with a `components/forms/` subdirectory for custom form creation.
- **Theming** — `ThemeEditorModal.tsx` for customizing the app's visual theme.

## Productivity Extras

- **Notepad** — `NotepadView.tsx` with a `components/notepad/` subdirectory.
- **Code Editor Tab** — `CodeEditorTab.tsx`, syntax-highlighted via Prism.js.
- **Voice-to-Text** — `VoiceToTextButton.tsx`, likely feeding into the Gemini integration for transcription/processing.
- **File Viewer** — `FileViewerModal.tsx`.
- **Keyboard Shortcuts** — `useGlobalKeyboardShortcuts.ts` hook for app-wide shortcuts.

## Auth

- **Login** — `LoginView.tsx`, backed by bcryptjs password hashing on the server side.
- **Settings** — `SettingsModal.tsx` for user-level preferences.

---

For the underlying stack these features are built on, see [[Architecture]].
