# Security Policy

Pebble is built to keep your conversations on your own computer. Reports about anything that weakens that
protection are taken seriously.

## Supported versions

Only the [latest release](https://github.com/oshyam/pebble-localLLM-release/releases/latest) receives security
fixes. Please update to it before reporting a problem.

## Reporting a vulnerability

Please do not open a public issue for a security problem. Email
[cadets.preload0v@icloud.com](mailto:cadets.preload0v@icloud.com)
with "Security" in the subject line and include:

- The Pebble version and your operating system.
- What the problem is and what an attacker could do with it.
- Steps to reproduce it.

Leave out real API tokens and private conversations.

The maintainer will review your report, keep you updated and credit you in the fix notes if you would like.
Please give the project a reasonable amount of time to release a fix before sharing details publicly.

## Scope

This policy covers the Pebble Chrome extension, its local runtime, the setup files and the setup website.
Examples include:

- A website or another program reaching the local runtime or reading stored conversations without permission.
- Conversation data leaving your computer.
- Setup files or downloads being tampered with or installed without a matching checksum.

Vulnerabilities in Node.js, llama.cpp or a downloaded model should also be reported to those projects.

## Verifying setup files

Download setup files only from this repository and compare them with `SHA256SUMS.txt`, as described in the
[README](../README.md#verify-your-download).
