# Git Branch Best Practices
> Use lowercase and hyphen-seperated, branch names should be descriptive.

## Branches Structure
* `master` – the stable production branch
* `develop` – the main development branch where new features are merged

## Branch Prefixes
* `feature/` – these branches are used for developing new features. Merged back to `develop`.
* `bugfix/` – these branches are used to fix bugs in the code. Merged back to `develop`.
* `hotfix/` – these branches are made directly from the production branch to fix critical bugs in the production environment. Merge to both `master` and `develop`.
* `release/` – these branches are used to prepare for a new production release. Merge to both `master` and `develop`.
* `docs/` – these branches are used to write, update, or fix documentation.
* `deployment/` – these branches are used to deploy bug fixes and features.

## Format
* `feature/[date]-[author-name]-[feature-name]`
* `release/x.x.x`
* `hotfix/[hotfix-name]`
* `bugfix/[main-issue]/[task]`

## Examples
* `feature/login-page`.
* `feature/api-authentication`.
* `bugfix/fix-login-error`.
* `bugfix/cart-total-wrong`.
* `release/v1.0`.
* `hotfix/fix-payment-bug`.
* `hotfix/security-patch`.
