# AC-09 · Insecure direct object references

**English** | [Tiếng Việt](summary.vi.md) · [Technical report](README.md) · [Access Control](../README.md)

## Finding

Two Live Chat exports produced `2.txt` and `3.txt`. The same session also received `1.txt`, another user’s conversation. The server failed to enforce read permissions for each transcript.

## Impact

The transcript in `1.txt` exposed the plaintext password for `carlos`. The My Account page and Solved status confirmed access to that account in the lab.

## Priorities

Check access before returning each transcript. Revoke the exposed password and use a password reset flow for support requests. Confirm that other users receive no transcript content unless explicitly authorized.

[Technical analysis](README.md#technical-analysis-and-evidence) · [SOC analysis](README.md#soc-analysis)
