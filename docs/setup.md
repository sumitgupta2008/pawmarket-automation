# Case-study setup and verification

This repository has no application source or credentials and cannot start the marketplace. Read the Mermaid architecture in README.md on GitHub and inspect docs/test-results.json.

For an authorized maintainer with the original private checkout and existing installed dependencies, focused offline verification used Node.js with --conditions=react-server --test --test-reporter=tap followed by the ten test files in test-results.json. The review harness removed provider environment variables and blocked HTTP, HTTPS, fetch and socket connection entry points. It did not load .env files, start services, call Stripe/Supabase, run database migrations or send emails.

Do not run deployment, live payment, local integration or operational recovery scripts just to reproduce this case study. Use isolated fixtures and mocked providers. A complete production security audit, live end-to-end verification and launch sign-off remain separate work.
