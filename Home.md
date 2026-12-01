## Releasing
1. Clone the repo to a fresh location
2. Checkout `develop`
3. `git checkout -b release/vX.Y.Z`
4. Modify `pyproject.toml` to change version to be `X.Y.Z`
5. Commit changes with message "Bump version to be X.Y.Z"
6. Push changes to github
7. Test
8. `git checkout main`
9. `git pull` to make sure it is up to date
10. `git merge --no-ff release/vX.Y.Z -m "Merging X.Y.Z to main"`
11. `git push`
12. `git checkout develop`
13. `git pull` to make sure it is up to date
14. `git merge --no-ff release/vX.Y.Z -m "Merging X.Y.Z to develop"`
15. `git push`
16. `git checkout release/vX.Y.Z`
17. `hub release create -t release/vX.Y.Z -m "vX.Y.Z Release" vX.Y.Z`

