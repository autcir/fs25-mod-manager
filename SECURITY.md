# Security

Report a problem in private: [open a security advisory](https://github.com/autcir/fs25-mod-manager/security/advisories/new). Please do not write it in a public issue.

What the program guarantees, and the tests check:

- it answers only on `127.0.0.1`;
- it never deletes files of the mod archive;
- it refuses paths outside the expected folders;
- it changes nothing while the game is running.

If one of these is not true on your computer, that is a security problem: tell us.
