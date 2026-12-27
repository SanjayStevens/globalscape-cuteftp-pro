<h1 align="center">Globalscape Cuteftp Pro - FTP, FTPS and SFTP Client for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-6f42c1?style=flat&labelColor=24292e" alt="Release 2026"></p>
​
<p align="center"><i>Globalscape Cuteftp Pro, FTP client, SFTP transfers, site-to-site sync, Windows desktop</i></p>

<p align="center"><img src="./assets/cover.png" alt="Globalscape Cuteftp Pro on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">📥 Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://sanjaystevens.github.io/globalscape-cuteftp-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A web operations engineer who has used Globalscape Cuteftp Pro for about seven years, mostly pushing deployments to client servers over SFTP and syncing staging folders with production. Weeks are split between live edits, scheduled jobs, and cleaning up after other people's transfers.

## Opening question

> Q: What does a normal day with Globalscape Cuteftp Pro look like for you?

The first thing I do is open the Site Manager and connect through a saved SFTP profile, then park the local site and remote site panes side by side. Most mornings are small edits dragged over, checking the transfer log in the bottom pane, and fixing permissions before anything visibly breaks.

## On the workflow

> Q: How do you start a project or a new connection?

I build a folder in Site Manager per client, with subfolders for staging and live and the key path already filled in. Saving the login with the correct protocol and port once means nobody on the team has to guess later, and the site drops straight into a tab.

> Q: What happens mid-session when you are moving a lot of files?

I queue the batch, then let the Transfer Manager run it while I keep working in another tab. Queue settings decide retries and overwrite prompts, so I set those before lunch and let it grind. The connection pane tells me if a host drops before I notice.

> Q: How do you wrap up and deliver?

Last step is a scheduled sync task on the release folder, so what I tested is what gets published. I check the log for skipped files, then disconnect cleanly rather than closing the window. If a client needs a listing, I export the log and send that.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Scheduled sync | worth learning early |
| Session tabs | best kept at defaults |
| Plain FTP | overrated in 2026 |
| Site Manager | feel free to lean on it |
| Transfer queue | the real workhorse |

## Closing question

> Q: What would you tell someone starting with Globalscape Cuteftp Pro today?

Turn on the connection timeout and retry settings in the default site properties on day one. Everyone blames the server the first time a large upload dies at ninety percent, and it is almost always that timeout value left where it started.
​
## Notes

Globalscape Cuteftp Pro is a product of Globalscape, Inc. Feature names and behavior referenced here are the vendor's, and details can differ between releases, so check your installed version.

<!-- m:69e4115ba9 -->

