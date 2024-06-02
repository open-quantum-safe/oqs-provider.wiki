Steps to perform a release

- If doing a release together with a `liboqs` release, run `python3 oqs-template/generate.py`: if code changes become visible, be sure to do a PR with this before the release; be sure to have code properly formatted as per [coding style documentation](https://github.com/open-quantum-safe/oqs-provider/blob/main/CONTRIBUTING.md#coding-style).
- If doing a release independent of a `liboqs` release, be sure to be able to generate code from the stated supported `liboqs` release "a.b.c" (by running `LIBOQS_BRANCH=a.b.c ./scripts/fullbuild.sh -F && ./scripts/runtests.sh -V`)
- Check all CI tests pass
- Check `./scripts/release-test.sh` passes on latest `openssl` and supported/latest `liboqs` release(s)
- Update "OQSPROVIDER_VERSION_TEXT" in `CMakeLists.txt`
- Update supported `liboqs` version in CI binary generator files in ".github/workflows" for Linux, MacOS, Windows. 
- Open `github` release UI by clicking on "Releases" and "Draft a new release"
- Select release tag matching contents of `OQSPROVIDER_VERSION_TEXT` and click "Generate release notes"
- Complete generated notes with high-level release description; do not yet click on "Publish release"
- Copy full release description to the top of `RELEASES.md`
- Add and commit this update to `main` branch ([clearing all caches in Actions recommended](https://github.com/open-quantum-safe/oqs-provider/actions/caches)) assuming you have "maintainer" rights allowing you to merge directly and operate all required github admin interfaces.
- In `github` release UI only now click on "Publish release" (best only in Draft mode so others can comment before finally marking release as final)
- Upgrade "OQSPROVIDER_VERSION_TEXT" in `CMakeLists.txt` to next "-dev" version for continued development and merge to "main".

