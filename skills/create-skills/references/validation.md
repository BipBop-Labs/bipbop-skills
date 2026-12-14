## 10. Validate the package

At minimum:

1. parse all JSON manifests;
2. validate the YAML frontmatter, and require a `name`, a `description`, and a body that are not empty;
3. check that each folder name is the same as its skill name, that the names are unique, and that they use `kebab-case`;
4. resolve relative links, and reject path traversal;
5. inspect symlinks and executable files;
6. run the repository tests, the linters, and the secret scan;
7. run the current first-party host validator when it is available;
8. install the plugin from an isolated local marketplace;
9. check that each expected `SKILL.md` is in the installed cache;
10. do these steps again from the Git-backed branch or tag before you announce that the distribution succeeded.

For this repository, run:

```bash
python3 scripts/validate.py
claude plugin validate .
```

Then run the isolated Claude and Codex installation commands in the repository README.
