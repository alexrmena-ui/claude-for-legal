---
name: setup
description: >
  Entry point for new installs of litigation-legal — runs the cold-start
  interview to build your practice profile (role, side, risk calibration,
  landscape, house style). Equivalent to /litigation-legal:cold-start-interview.
  Use this after installing the plugin for the first time.
argument-hint: "[--redo | --check-integrations]"
---

# /setup

This skill is the new-install entry point for `litigation-legal`. It delegates
immediately to `/litigation-legal:cold-start-interview`, passing through any
flags the user supplied (`--redo`, `--check-integrations`).

Run the `cold-start-interview` skill now with the same arguments, if any.

> **Why this exists:** the install instructions say `/litigation-legal:setup`.
> This command honours that, so new users don't hit a dead command after
> following the quickstart.
