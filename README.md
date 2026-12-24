# ggrp-mcp

A Model Context Protocol (MCP) server for diagnosing faults on machines watched by [Grandt Gruppe](https://www.grandtgruppe.com/).

On a support call, it lets an AI assistant put questions to a client's machine: what has failed, what it logged, how full the disks are.

## What it can and can't do
- It only works while the client has a support session open on their own machine.
- It asks from a fixed list of questions. It can't run commands or change anything.
- The machine opens no ports. It collects questions over its own outgoing, encrypted connection.
- Each machine has its own ID and its own Fernet key.
- The client can read every question that was asked.

## Source code
This project is private and the source isn't published here. This page exists to say what it is.

See [grandtgruppe.com](https://www.grandtgruppe.com/).

Copyright 2026 Grandt Ashworth. All rights reserved.
