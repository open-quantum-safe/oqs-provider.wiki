Steps to perform a release

- If syncing with `liboqs` run `python3 oqs-template/generate.py`: if code changes become visible, be sure to do a PR with this
- Check all CI tests pass
- Update "OQSPROVIDER_VERSION_TEXT" in `CMakeLists.txt`
- Open `github` release UI by clicking on "Releases" and "Draft a new release"
- Select release tag matching contents of `OQSPROVIDER_VERSION_TEXT` and click "Generate release notes"
- Complete generated notes with high-level release description; do not yet click on "Publish release"
- Copy full release description to the top of `RELEASES.md`
- Add and commit this documentation-only update (with "[skip ci]" mark) to `main` branch
- In `github` release UI only now click on "Publish release" (best only in Draft mode so others can comment)

