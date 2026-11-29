# ResearchDeck

**Your research. Your deadlines. One workspace.**

ResearchDeck is a research-focused productivity and task management platform designed for researchers, academics, postgraduate students, and research professionals managing multiple projects and responsibilities.

Unlike conventional to-do applications, ResearchDeck is designed around academic workflows, including manuscript preparation, peer review, grant applications, computational experiments, teaching, collaborations, and research deadlines.

## Features

- **Research workspace** — Organise tasks across multiple research projects and academic responsibilities.
- **Daily focus dashboard** — Prioritise important tasks, track progress, and identify overdue deadlines.
- **Structured task management** — Assign categories, priorities, statuses, deadlines, next actions, and detailed notes.
- **Cross-device synchronisation** — Access and update tasks across macOS and mobile devices through a shared cloud database.
- **Offline access** — Manage tasks locally and synchronise changes when connectivity is restored.
- **Calendar reminders** — Export research deadlines to compatible calendar applications.
- **Email deadline capture** — Extract potential deadlines from manually supplied email excerpts.
- **Dark-mode interface** — A clean, distraction-free workspace.
- **Mobile-first experience** — Install the web application directly on the iPhone Home Screen without requiring Developer Mode.
- **Data ownership** — Connect to your own Supabase project and retain control over your research task data.

## Research Workflows

ResearchDeck supports a range of academic activities:

- Research project management
- Manuscript preparation and revision
- Journal peer-review deadlines
- Grant and funding applications
- PhD and fellowship applications
- Computational experiments
- Teaching and academic administration
- Collaborator and supervisor follow-ups
- Career development and job applications

Custom project categories allow the workspace to adapt to individual research requirements.

## Architecture

ResearchDeck follows a hybrid application architecture consisting of a native macOS application and a mobile-first Progressive Web App (PWA), connected to a shared Supabase backend.

| Component | Technology |
|---|---|
| macOS application | SwiftUI |
| Native local storage | SwiftData |
| Mobile web application | HTML, CSS, JavaScript |
| Progressive Web App | Service Workers, Web App Manifest |
| Cloud database | Supabase, PostgreSQL |
| Authentication | Supabase Auth |
| Database security | Row-Level Security |
| Native credential storage | Apple Keychain |
| Calendar integration | iCalendar (.ics) |
| Web deployment | GitHub Pages |

Both clients support manual synchronisation and automatic synchronisation while active.

## Getting Started

### Backend Configuration

1. Create a Supabase project.
2. Configure the database using the ResearchDeck backend setup script supplied with the native application package.
3. Create an authenticated user.
4. Obtain the Supabase project URL and publishable API key.
5. Enter these credentials in the application's synchronisation settings.

### macOS

1. Obtain the native application source code.
2. Open the Xcode project.
3. Configure application signing.
4. Select My Mac as the build destination.
5. Build and run the application.
6. Connect to your Supabase account.

### iPhone and Mobile Devices

1. Deploy the web application using GitHub Pages or another HTTPS hosting provider.
2. Open the deployed application in Safari.
3. Select Share → Add to Home Screen.
4. Launch ResearchDeck from the Home Screen.
5. Connect using the same Supabase account as the macOS application.

No Apple Developer membership or Developer Mode is required for the mobile web application.

## Privacy and Security

ResearchDeck follows a bring-your-own-backend approach, allowing users to maintain control over their cloud database and authentication settings.

Task records are protected using PostgreSQL Row-Level Security. Authentication sessions are stored locally on each device.

Users should never publish private task backups, passwords, secret API keys, confidential correspondence, or sensitive research data in the repository.

## Development Roadmap

### Current Features

- [x] Native macOS application
- [x] Mobile-first Progressive Web App
- [x] Research-specific project organisation
- [x] Structured task creation
- [x] Daily focus dashboard
- [x] Dark-mode interface
- [x] Supabase cloud synchronisation
- [x] Offline task management
- [x] Manual synchronisation
- [x] Calendar event export
- [x] Rule-based email deadline capture

### Planned Features

- [ ] AI-powered research productivity agent
- [ ] Gmail and Microsoft Outlook integration
- [ ] Automated email summarisation
- [ ] Intelligent deadline and action-item extraction
- [ ] Automated peer-review deadline tracking
- [ ] AI-generated daily research briefings
- [ ] Push notifications and email reminders
- [ ] Automatic calendar synchronisation
- [ ] Interactive subtasks and checklists
- [ ] Recurring tasks
- [ ] Research progress analytics
- [ ] Collaborative research workspaces
- [ ] AI-assisted research prioritisation

## Project Vision

ResearchDeck aims to evolve beyond traditional task management into an intelligent research productivity ecosystem that reduces the administrative and cognitive burden associated with academic work.

The long-term objective is to integrate research activities, academic correspondence, project milestones, deadlines, and AI-assisted workflow management into a unified workspace.

## Contributing

Suggestions, feature requests, bug reports, and contributions are welcome. Please use GitHub Issues to report problems or propose improvements.

## Development Status

ResearchDeck is under active development. The native application and cloud synchronisation have been tested on Apple devices. The latest hybrid web release requires further deployment and device testing.

## Acknowledgements

Built with the objective of making research workflows more organised, accessible, and manageable for the academic community.

---

**ResearchDeck — Spend less time managing research and more time doing it.**
