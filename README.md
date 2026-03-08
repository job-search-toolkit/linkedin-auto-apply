# LinkedIn Auto Apply

Chrome extension that automates LinkedIn job applications. Smart targeting, human-like behavior, application tracking.

## How It Works

1. Upload your resume and set job preferences
2. Extension monitors LinkedIn for matching jobs
3. Calculates fit score using resume-matcher engine
4. Applies to jobs above your threshold via Easy Apply
5. Tracks all applications in a dashboard

## Features

- **Smart targeting** — Only applies to jobs that match your criteria and score above threshold
- **Easy Apply automation** — Fills forms, answers screening questions, uploads resume
- **Human-like behavior** — Random delays, natural mouse movements, session limits
- **Application tracking** — Dashboard with stats, export to CSV
- **Rate limiting** — Configurable daily caps to avoid LinkedIn restrictions
- **Multi-resume** — Auto-selects best resume version per job
- **Cover letter generation** — Auto-generates tailored cover letter per application
- **Company blacklist/whitelist** — Control which companies you apply to

## Tech Stack

- **Extension**: Manifest V3, TypeScript, Vite
- **Content Scripts**: LinkedIn page parsing and interaction
- **Background**: Service worker for scheduling and state management
- **UI**: Popup (quick status) + Options page (full settings)
- **Matching**: Integration with resume-matcher scoring engine

## Development

```bash
npm install
npm run dev        # Build with watch mode
npm run build      # Production build
```

Load unpacked extension from `dist/` in `chrome://extensions`.

## Safety

- Max 10 applications/day by default (configurable)
- Human-like delays between actions (2-8 seconds)
- Session-based activity limits
- Automatic pause on unusual LinkedIn responses
- Never applies when logged out

## Part of [Job Search Toolkit](https://github.com/job-search-toolkit)

| Tool | Description |
|------|-------------|
| [resume-matcher](https://github.com/job-search-toolkit/resume-matcher) | Resume ↔ JD matching & optimization |
| [linkedin-optimizer](https://github.com/job-search-toolkit/linkedin-optimizer) | LinkedIn profile analysis & improvement |
| **[linkedin-auto-apply](https://github.com/job-search-toolkit/linkedin-auto-apply)** | Chrome extension for automated LinkedIn applications |
| [cover-letter-gen](https://github.com/job-search-toolkit/cover-letter-gen) | Tailored cover letter generation |
| [interview-prep](https://github.com/job-search-toolkit/interview-prep) | AI-powered interview preparation |

## License

MIT
