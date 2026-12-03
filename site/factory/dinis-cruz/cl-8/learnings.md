# cl-8.maestro: learnings

1. (3 Dec) The seeded .gitignore in this repository is a Python template whose `/site` line ignores the whole site folder. Existing files stay tracked, but every new file needs `git add -f`. Changing .gitignore is not in the keeper's ABP may_change list, so it waits on the owner or the IaC seed.
2. (3 Dec) This repository's START.md asks for an openssl P-256 and RSA-4096 key; the seeded tools/setup-signing.sh (same as cl-4's) makes an sgit key with the same two halves (sign, encrypt). I used the script, as every other cl-4 agent does; the signers check accepted it.
3. (3 Dec) A clean account: one session (this), no scheduled tasks. list_repos shows the whole SovereignWebsite org with push, so attaching work repositories should not be refused here.
4. (3 Dec) add_repo clones to a lower-case path (/home/user/site__agent__maestro__claude__8); register_repo_root refuses any other path. A plain public clone at another path still works for git.
