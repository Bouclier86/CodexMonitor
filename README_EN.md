# Codex Monitor

[Русский](README.md#русский) · [Releases](https://github.com/Bouclier86/CodexMonitor/releases) · [Roadmap](ROADMAP.md) · [Report an issue](https://github.com/Bouclier86/CodexMonitor/issues/new/choose) · [Security](SECURITY.md)

Codex Monitor is a Windows widget for monitoring Codex sessions in Visual Studio Code, Windows Terminal, and virtual machines. It displays session progress, completed replies, and requests for input or approval. Selected ChatGPT conversations in Chromium can be included in the same list.

![Codex Monitor widget with the ChatGPT Plus five-hour and weekly limits](docs/screenshots/widget.plus-limits.en.png)

The screenshots show the standard application layout with demonstration data and GPT-6.3 Astra and GPT-6.2 Sol model labels. The Plus example shows five-hour and weekly limits. The Pro 200 example shows the weekly limit.

<details>
<summary><strong>Widget with Pro 200</strong></summary>

![Codex Monitor widget showing a ChatGPT Pro 200 example](docs/screenshots/widget.pro-200.en.png)

</details>

<details>
<summary><strong>Activity calendar</strong></summary>

![Completed answers calendar in Codex Monitor](docs/screenshots/activity.en.png)

</details>

<details>
<summary><strong>Announcements</strong></summary>

![Announcements feed with upcoming events, Codex resets, and news](docs/screenshots/announcements.recent-feed.en.png)

</details>

<details>
<summary><strong>Connections</strong></summary>

![Connected sources in Codex Monitor](docs/screenshots/connections.overview.en.png)

</details>

## Features

- **Chats and sources.** A chat list, a source overview, and an activity feed. Search, rename, hide, or browse archived chats. Group chats by node, project, or custom group and arrange sources manually. New chats can be added automatically, reviewed, or ignored.
- **Pinning and Return later.** A pushpin identifies pinned chats, which move to the top of their group and the activity feed. **Return later** adds a separate bookmark and includes the chat in the corresponding filter. Bookmarks persist after reading, new replies, renaming, and restarting. The card menu also removes them.
- **Session navigation.** When a verified route is available, a card opens the VS Code workspace, Windows Terminal window, or conversation in the connected Chromium profile. If a chat matches several VS Code workspaces, the widget remembers the selection for that chat. Linked virtual machines can be opened in VMware Workstation. Supported windows and tabs have a brief return period after confirmed closure. Existing CLI sessions can be resumed.
- **Notifications.** Banners and audio for completed replies, input, approvals, and interruptions. Matching events can be grouped. Filter chats requiring attention, mark them as read, snooze notifications, select the display and sound, or preview a banner. Temporary source and event rules last from 15 minutes to 8 hours. A notification can open the session when a route is available.
- **Context, models, and usage.** The widget shows duration, model, reasoning effort, context, and compactions as reported by the source. Chromium model and mode are available when the extension observes their labels. The last confirmed context and compaction values stay visible during the next request. View the reported limit windows, remaining usage, reset countdowns, and available resets for each account. If several nodes observe the same account, the widget uses the latest reading. An observed quota refill remains visible until acknowledged.
- **Activity.** Confirmed completed Codex replies for the current day, week, and month, counted from the start of monitoring. The 53-week calendar uses a fixed color scale.
- **Announcements.** Separate sections for upcoming events, Codex resets reported by OpenTheRank, and recent posts. The feed brings together public OpenAI, Codex, and ChatGPT updates, presentations, and incident reports. Choose sources, open or copy links, and enable news notifications or reminders for events with a published start time. The feed requires no API key.
- **Preferences and settings transfer.** English and Russian interfaces, theme, layout and clock settings, demonstration mode, Windows startup, and notification-area integration. A `.cmsettings` file transfers appearance, notification, and chat selection preferences. Pairings and credentials are stored separately in the Windows profile.
- **Diagnostics and maintenance.** The information button on each source shows the latest exchange, data freshness, and recent connection or collection issues. Use **Nodes and integrations** to pause a node, test its connection, check and repair Codex hooks for the selected profile, or save an anonymized report.

## Setup

The portable Windows x64 package includes the .NET runtime. Extract the archive and run `CodexMonitor.exe`. The same file can run as a receiving widget, a node, or a widget with local Codex monitoring enabled.

1. For local Codex monitoring, select **Main PC | local Codex** and connect the profile.
2. To monitor another computer or virtual machine, run the application in **Node** mode. Pair it over the local network with a one-time invitation under **Nodes and integrations**. For supported virtual machines, the setup guide offers discovery and configuration via VMware Tools.
3. For ChatGPT monitoring, connect the Chromium extension and select conversations on `chatgpt.com`. Browser monitoring can be paused. Demo mode is available for reviewing the interface.

The application checks the stable GitHub channel on startup and once a day. A manual check is available next to the version number. Eligible stable updates are applied after package verification. To install a beta, exit Monitor and replace the executable. Settings and pairings are retained in the Windows user profile.

## Data and diagnostics

Monitor processes status events and metadata. The Chromium extension observes selected conversations on `chatgpt.com`. Message text, cookies, and browser authorization tokens are not sent for monitoring. Title sharing is configurable. Nodes sign snapshots. New pairings require encrypted snapshots. Settings and history are stored on the user's computers.

An anonymized report can be exported through **Nodes and integrations** → **Diagnostics** → **Save report**. For a remote problem, review and include the reports from the widget and the affected node.

