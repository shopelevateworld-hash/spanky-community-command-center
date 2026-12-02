# SPANKY X COMMANDER

Member-facing community mission control for BANK OF SPANKY.

## Included
- Navy-blue and gold responsive member dashboard
- SPANKY HOLDER entry screen
- Mission board with claim and proof-submission flow
- Read-only approved tweet feed
- Community update banner
- Main planner and Discord links

## Publish
This repository is intended for GitHub Pages. In the repository settings, open **Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.

The expected public URL is:

`https://shopelevateworld-hash.github.io/spanky-community-command-center/`

## Important security and sync notes
The current entry screen is a lightweight front-end gate, not secure authentication. The shared access code is present in the browser JavaScript and can be discovered or bypassed. Do not use it to protect sensitive information or privileged operations.

Mission claims and proof submissions currently save in the member's own browser only. They are not yet shared with an administrator or other members.

The read-only tweet feed loads from `feed.json`. The main BANK OF SPANKY planner currently stores its content in browser localStorage, and the existing Cloudflare Worker currently exposes GET-only routes. Therefore planner changes do not automatically publish to this dashboard yet. Automatic cross-device publishing and alerts require a secured publishing endpoint and shared storage (for example, a Cloudflare Worker with a KV or D1 binding), plus a publish action in the main planner. Do not put an admin secret in public front-end code.

Members have no edit or delete controls for tweets.
