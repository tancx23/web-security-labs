# AC-05 · Broken access control exposed the user list and allowed account deletion

**English** | [Tiếng Việt](summary.vi.md) · [Technical report](README.md) · [Access Control index](../README.md)

**Scope** · User administration in the PortSwigger Web Security Academy training environment.

## Finding and impact

A test session without administrative privileges could view two usernames and delete `carlos`. The application confirmed the deletion and the resulting list contained only `wiener`. In a live service, the affected user could lose access.

[Initial account list](README.md#figure-5) · [Confirmed outcome](README.md#figure-7) · [All seven captures](README.md#technical-analysis-and-evidence)

## Recommended action

Authorize user listing and account deletion separately in the application. Review how the proxy and application resolve paths to establish the cause. The evidence confirms the impact but does not identify the specific configuration rule at fault.

**Closure criteria** · Standard users cannot view the list. Read-only administrators cannot delete accounts. Each denied deletion produces an audit record and leaves the target account intact.
