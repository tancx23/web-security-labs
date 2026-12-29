# Authentication

[Home](../../README.md) · [English Summaries](../../README.en.md) · [Tóm tắt tiếng Việt](../../summary.vi.md)

| ID | Lab | Difficulty | Finding | Report |
| --- | --- | --- | --- | --- |
| **AUTH-03** | Password reset broken logic | Apprentice | Empty `temp-forgot-password-token` allowed resetting `carlos`'s password to `11111` via `username` parameter. | [EN](03-password-reset-broken-logic/README.md) · [VI](03-password-reset-broken-logic/README.vi.md) · [Summary EN](03-password-reset-broken-logic/README.en.md) · [Summary VI](03-password-reset-broken-logic/summary.vi.md) |
| **AUTH-02** | 2FA simple bypass | Apprentice | Direct navigation to `/my-account` after `POST /login` bypassed `/login2` 2FA verification for `carlos`. | [EN](02-2fa-simple-bypass/README.md) · [VI](02-2fa-simple-bypass/README.vi.md) · [Summary EN](02-2fa-simple-bypass/README.en.md) · [Summary VI](02-2fa-simple-bypass/summary.vi.md) |
| **AUTH-01** | Username enumeration via different responses | Apprentice | `POST /login` exposed valid username `ao` via distinct error message & length, enabling password brute-force (`abc123`). | [EN](01-username-enumeration-via-different-responses/README.md) · [VI](01-username-enumeration-via-different-responses/README.vi.md) · [Summary EN](01-username-enumeration-via-different-responses/README.en.md) · [Summary VI](01-username-enumeration-via-different-responses/summary.vi.md) |
