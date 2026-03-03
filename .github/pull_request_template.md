## What changed
Added a pull request template, a personal checklist, and a "How to run" section in the README.

## Why
These changes help keep the project organized and make it easier for reviewers to understand and test new changes.

## How to test
1. Activate the virtual environment:
   - Windows: `source .venv/Scripts/activate`
   - Mac/Linux: `source .venv/bin/activate`
2. Run the tests:
   `pytest tests/ -v`
3. Make sure all tests pass successfully.

## Checklist
- [ ] I tested the changes locally
- [ ] All tests pass
- [ ] I removed debug print statements
- [ ] The README is updated if needed
- [ ] This PR contains one clear change