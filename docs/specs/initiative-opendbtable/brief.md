---
title: "OpenDBTable product brief"
template: brief
status: draft
created: "2026-12-31"
updated: "2026-12-31"
---

# OpenDBTable product brief

## Executive summary

OpenDBTable is a free, open source desktop app to look into databases, whether they speak SQL or not, on macOS, Windows, and Linux. It is built around one promise: **looking at data never changes it, and changing it is always a deliberate act.**

The first usable version opens SQLite files and local Redis servers, runs SQL queries, and edits SQLite data with a review before anything is written. More engines follow behind one shared contract.

## The problem

A person who works with several kinds of databases needs to answer simple questions many times a day: what is in there, what does this row hold, why is this value wrong. Three things get in the way.

- **One tool per family.** The habits learned with tables do not carry over to keys or documents.
- **Fear of breaking something.** The same window that shows production data can often change it, by a slip of the keyboard.
- **Trust.** The tool receives passwords and private data. The person cannot always see what it does with them.

`[ASSUMPTION: these problems come from the general practice of the field, not from interviews. The project has no user research yet.]`

## The solution

A native window with a list of connections, a list of what each database contains, and one data grid that behaves the same for a table, a query result, and a key. Every session opens in read-only mode. Changes are prepared, reviewed as exact statements, and applied together or not at all. Passwords stay in the credential store of the operating system.

## What makes it different

- **Read-only is the starting point,** and the engine or its driver enforces it. It is not a warning that people learn to click away.
- **SQL and NoSQL share the same screens.** An engine declares what it can do; the app shows only that.
- **Nothing leaves the computer.** There is no account, no usage data, and no update check.
- **Every engine proves itself.** "Supported" means that it passes a public suite, not that it appears in a list.

These are choices, not secrets. Others can copy them; the advantage, if any, is to hold to them from the first line of code.

## Who it serves

- **First: the developer who works alone or in a small team.** They have a file or a local server open all day and want an answer in seconds.
- **Then: the person who analyses data** and knows enough SQL to be useful, but not enough to feel safe.
- **Later: the person who runs shared servers** and needs encryption and strict limits.

It is not made for people who administer servers, users, and backups all day.

## Success criteria

- A first page of rows appears in less than a second on a 1 GB file.
- The window never freezes, and Stop really stops.
- Four people out of five succeed without help the first time.
- At least one SQL and one NoSQL engine pass the whole suite.
- No reported case of a change that the person did not confirm.

The exact measures are in the [PRD](prd.md#okrs).

## Scope

**In the first usable version:** SQLite files, saved connections, SQL queries with Stop and history, filters and sorting, local Redis servers, stored passwords, and safe editing of SQLite data.

**Later:** encrypted connections and SSH tunnels, PostgreSQL, import and export, the three platforms at the same level, and more engines.

**Not planned:** server administration, team accounts, synchronization, and usage statistics.

## Vision

A person who meets a database they have never seen opens it in OpenDBTable first, because it is quick and because it cannot hurt. A contributor who misses an engine adds it in one package, and the suite tells everyone what works.

The list of 150 databases in the [README](../../../README.md#target-databases) stays what it is: a direction, not a promise.

## Assumptions

- The three problems above are real for the people described; the observed sessions of OKR-4 are the first test.
- Developers who work alone are the best first audience, because they use local files and local servers, which need no encryption.
- Being free and open source is enough reason to try a young tool; nobody has confirmed it.
- Blood, an early pre-alpha language, can carry a desktop app of this kind. The first epic is the test.
