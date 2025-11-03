## Branch Stratergy
To ensure the codebase is in working condition and as a redundancy, we follow the following branching stratergy:

<img width="629" height="193" alt="Screenshot 2025-11-03 at 12 52 25" src="https://github.com/user-attachments/assets/6feeecb7-90da-474e-9720-7a1324689679" />

**Branch Structure**
- `main` : The protected main branch of the project and will only be merged after the `feature` branch has been tested and working
- `feature` : The branch where individual features will be merged after completion
- `working` : The branch for individual implemetation of feature

## Branch Naming
To maintin a consistent naming structure of our branches, we follow the following branch naming scheme:

`<scope>/<description>`

**Common branch scopes**
- `feat` : A branch for feature implementation
- `fix` : A branch for bug fixing
- `test` : A branch for anything related to code testing
- `refactor` : A branch to refactor existing code and does not affect any actions

**Example:** `feat/shortest-path-calculation`

## Commits
To maintain a standard and clean project history, we follow the Conventional Commits standard. All commit messages should be structured as follows: 

`<type>[optional scope]: <description>`

**Common Types:**
- `feat`: A new feature (eg. `feat: added route details panel`)
- `fix` : A bug fix (eg. `fix: corrected calculation error`)
- `docs` : A documentation only changes (eg. `docs: added section in readme`)
- `style` : A change in code style and does not affect the meaning of the code (whitespaces, code formatting)
- `refactor` : A change in code that does not fix a bug or adds a feature
- `test`: A change in test related code (new test case or modified test)
- `chore` : A change in the build process or auxiliary tools (eg. adding or removing dependencies)

**Example:** `feat(api): add error handling when route is not found`