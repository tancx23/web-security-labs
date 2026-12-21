# Product image service disclosed Linux account data

**English** | [Tiếng Việt](summary.vi.md)

[Portfolio](../../../README.md) · [Path Traversal](../README.md) · [Full technical report](README.md)

**Executive summary · PortSwigger Web Security Academy · Lab 01**

A product image endpoint returned Linux account records. The valid image and the exposed file both arrived with HTTP status `200 OK` and content type `image/jpeg`. I distinguished them by examining the response bodies in Burp Suite.

## What the evidence shows

The lab exposed account names, user and group IDs, home directories and login shells. The four captures provide no evidence of plaintext password disclosure or changes to the server.

## Recommended action

Restrict the service to approved product images. Verify that it rejects resources outside the image collection before reading them and that valid products still display the correct images.

## Monitoring recommendation

Record the resource classification and the access decision against a request ID. This gives analysts a way to distinguish a small product thumbnail from an unintended file disclosure without retaining response bodies.

**Status** · Confirmed in the training lab. Remediation has not been verified.

[View the four Burp Suite captures](README.md#evidence) · [Review the acceptance criteria](README.md#remediation-and-acceptance-criteria) · [Read the SOC analysis](README.md#soc-analysis)
