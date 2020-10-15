## Author
1. MOST IMPORTANT - Keep your PRs small!! Doing this creates less work for the reviewer and merge conflicts
2. Update your branch with master before making PR
3. Remove all commented code (that is not necessary)
4. Ensure components are aptly names in upper CamelCase
5. Imports should be separated with a blank line between packages and internal
6. Remove unused imports
7. Fix all relevant warnings and errors (if they allow you to compile and run) that appear when local deploying
8. Run linting - I'll try to set this up in the CI 

## Reviewer
1. Run the branch locally to see any build issues
2. if warnings/errors appear in edited files, ask author to fix these
3. Review styling for files changed
4. Does the code added make sense? Is it breaking other code? 
5. Is the code readable to a human and not repeating itself?
6. In reference to CSS, make sure to cross-reference the values with the Figma file 
7. Go into Chrome Debugger Tools and check for responsiveness on Desktop, Tablet, and Mobile 