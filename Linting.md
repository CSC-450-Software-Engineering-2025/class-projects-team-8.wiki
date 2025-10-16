# Linting Guide

This project uses **ESLint** to check code quality and maintain consistent formatting across all TypeScript and React files.

## Check for Issues

Run the following command to scan your code:

```bash
npx eslint "src/**/*.{ts,tsx,js,jsx}"
```
To automatically fix common problems (like spacing or unused imports):
```bash
npx eslint "src/**/*.{ts,tsx,js,jsx}" --fix
```
## Notes
- Some issues (like TypeScript type errors) cannot be auto-fixed and must be corrected manually.
- If a variable is intentionally unused (e.g., placeholder data), you can disable the warning for that line:
```bash
// eslint-disable-next-line @typescript-eslint/no-unused-vars
const SAMPLE_USERS = [...]
```