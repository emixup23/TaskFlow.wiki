# Contributing

Issues and pull requests are welcome. If you're planning a larger change, please open an issue first to discuss what you'd like to change before writing code.

## License

TaskFlow is licensed under the MIT License — see the `LICENSE` file in the repository root for details.

## Suggested workflow

1. Fork/branch from `main`.
2. `npm install` and `cp .env.example .env`, filling in your own `GEMINI_API_KEY`.
3. Make your change.
4. Run `npm run lint` to type-check.
5. Run `npm run build` to confirm the production build still succeeds.
6. Open a pull request describing the change and, if it touches a feature area covered on the [[Features]] page, consider updating that page too.
