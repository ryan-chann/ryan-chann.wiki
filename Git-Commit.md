# Git Commit Message Best Practices
> Use present tense, be specific on what changed and why did I make the changes along with the context. 

## Commit Types
* `feat` – a new feature is introduced with the changes.  
* `fix` – a bug fix has occurred.   
* `refractor` – refactored code that neither fixes a bug nor add a feature.  
* `docs` – updates to documentation such as the README or other markdown files. 
* `style` – changes that do not affect the meaning of the code, likely related to code formatting such as white-space, missing semi-colons, and so on.  
* `test` – including new or correcting previous tests.   
* `perf` – performance improvements. 
* `ci` – continuous integration related. 
* `build` – changes that affect the build system or external dependencies. 
* `revert` – revers a previous commit. 

## Format
* `[commit-type]: [description]`
  
## ✅ Good Examples
* `feat: add contact.html with a basic form and styling`. 
* `fix: update broken footer link to the correct contact page`. 
* `refractor: restructure homepage sections for better readability`. 
* `docs: update README with instructions for setting up the project`. 
* `perf: optimize homepage images to reduce load time`. 
* `test: add accessibility test for navigation landmarks`. 
* `ci: update GitHub Actions to deploy HTML changes automatically`. 
* `revert: revert "feat: add dark mode toggle" due to layout issues`. 

## ❌ Bad Examples
* `feat: new page`. 
* `fix: fixed some links`. 
* `refractor: changed some divs`. 
* `docs: updated some text`. 
* `perf: made site faster`. 
* `test: added some tests`. 
* `ci: changed workflow`. 
* `revert: undo changes`. 
