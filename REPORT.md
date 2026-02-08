# ESLint Configuration Report

## Steps I followed
1. I created a new Node.js project using `npm init -y`.
2. I installed and configured ESLint using `npm init @eslint/config`.
3. ESLint created a configuration file (`eslint.config.js`).
4. I modified ESLint rules for:
   - `semi` to require semicolons
   - `quotes` to require double quotes
5. I created a file called `yourfile.js` and ran ESLint using:
   - `npx eslint yourfile.js`
6. I took a screenshot of the ESLint output and added it to the README.

## Issues encountered and how I fixed them
- At first, ESLint showed style errors such as missing semicolons.
- I used `npx eslint yourfile.js --fix` to automatically fix issues.
- I also updated the rules in the ESLint config file to match my preferred style.

## Observations
ESLint helps maintain code quality by:
- Finding syntax problems early
- Enforcing consistent style across files
- Reducing bugs by warning about risky patterns
- Making teamwork easier by using the same coding rules
