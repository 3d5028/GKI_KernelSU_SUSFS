corot thin-LTO verify (ci-thin-verify.yml) lives in this repo because hooks:
- build.yml is local here (uses: ./.github/workflows/build.yml, secrets: inherit works)
- KEYSTORE/KEYSTORE_PASSWORD/KEY_ALIAS/KEY_PASSWORD secrets are already set here

The companion repo 3d5028/corot-kernel-proj holds scripts + docs:
  https://github.com/3d5028/corot-kernel-proj
(from a cross-repo reusable workflow call, secrets: inherit is forbidden and
 build.yml does not declare workflow_call secrets -> startup_failure)
