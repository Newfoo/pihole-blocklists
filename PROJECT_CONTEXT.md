Pi-hole Blocklists — Project Handoff

Last updated: December 17, 2026
Project status: Active
Primary objective: Maintain custom Pi-hole DNS blocklists through GitHub while learning GitHub version-control workflows.

1. Project Overview

This project uses GitHub as the central location for managing custom Pi-hole DNS blocklists.

The user is learning GitHub while building a maintainable DNS filtering system that supports version tracking, controlled changes, and recovery.

The first use case is blocking Roku advertising and tracking domains.

Project Goals

1. Maintain custom blocking domains in GitHub instead of creating individual Pi-hole deny rules.
2. Organize blocklists by device category or purpose.
3. Use GitHub commits to maintain change history.
4. Learn branches, pull requests, code review, and merging.
5. Verify domain blocking before considering changes successful.
6. Make custom blocklists easy to restore on a replacement Pi-hole installation.
7. Avoid breaking legitimate streaming services or device functionality.

2. Environment

* DNS filtering: Pi-hole v6.
* Network infrastructure: UniFi.
* Roku device: Connected to a dedicated IoT network.
* Pi-hole group: Roku.
* GitHub repository: pihole-blocklists.
* Primary custom blocklist: lists/roku.txt.
* Repository intended to be public so Pi-hole can retrieve raw files without authentication.

The exact GitHub repository URL should be verified by the next agent.

Do not assume that the GitHub repository contains every domain previously discussed.

3. Repository Structure

Current intended structure:

pihole-blocklists/
├── README.md
├── PROJECT_CONTEXT.md
└── lists/
    └── roku.txt

The README explains the repository’s purpose and usage.

The PROJECT_CONTEXT.md file documents project history, decisions, current status, and next steps.

The lists/roku.txt file contains domains downloaded by Pi-hole.

4. GitHub Integration

Pi-hole subscribes to a raw GitHub file URL using the following pattern:

https://raw.githubusercontent.com/USERNAME/pihole-blocklists/main/lists/roku.txt

USERNAME must be replaced with the repository owner’s actual GitHub username.

Updating a List

1. Open the list file in GitHub.
2. Add or remove the desired domains.
3. Commit the changes.
4. Run Update Gravity in Pi-hole.
5. Verify that the updated domains are processed.
6. Check the Pi-hole Query Log to confirm expected behavior.

Pi-hole also retrieves subscribed lists during scheduled Gravity updates.

Group Management

The Roku blocklist is intended to be assigned to the Pi-hole group named Roku.

The Roku client must belong to that group for the group-specific list to apply.

Clients may also belong to Default to receive standard blocking rules.

An adlist assigned to Roku does not automatically apply to every device on the IoT network.

5. Roku Blocking Domains

The following domains were discussed as part of the custom Roku blocklist:

display.ravm.tv
p.ads.roku.com
ads.roku.com
admeasurement.roku.com
track.sr.roku.com
bif.sr.roku.com
traces.sr.roku.com
p.ravm.tv

The user previously had four manually configured Pi-hole deny rules:

p.ads.roku.com
track.sr.roku.com
bif.sr.roku.com
traces.sr.roku.com

The user requested that these be migrated into GitHub.

The next agent should inspect lists/roku.txt to verify which domains are currently present.

Additional Domains Investigated

These were discussed as potential candidates, but their current inclusion or effectiveness has not been verified:

identity.ads.roku.com
ads-us-east-1.delivery.roku.com
tpc.googlesyndication.com
images.sr.roku.com
scribe.logs.roku.com

Do not automatically add these domains.

Some Roku-related domains may support thumbnails, streaming services, authentication, or other legitimate functionality.

6. Confirmed Pi-hole Behavior

The user verified that Pi-hole was receiving DNS queries from the Roku.

Initially, p.ravm.tv appeared as an allowed DNS query.

The domain was subsequently added to the GitHub blocklist, followed by a Gravity update.

The user confirmed that p.ravm.tv then appeared as blocked.

This provides evidence that the GitHub blocklist integration is functioning for that domain.

Important Query Log Interpretation

The Pi-hole Query Log was initially misinterpreted during troubleshooting.

Correct interpretation of the observed interface:

* Green query rows indicate allowed requests.
* The red Deny button is an available action, not the status of the existing query.
* A query that is forwarded or served from cache may still be allowed.
* Always inspect the actual query status before concluding whether a domain is blocked.

7. Outstanding Issue: Roku Home-Screen Ads

The user reports that advertisements remain visible on the right side of the Roku home screen even after p.ravm.tv was successfully blocked.

The issue is unresolved.

Troubleshooting Completed

* Confirmed DNS queries from the Roku are reaching Pi-hole.
* Confirmed Pi-hole can block Roku-related requests.
* Confirmed p.ravm.tv changed from allowed to blocked after the GitHub list update.
* Rebooted the Roku.
* Observed that home-screen advertisements remained visible.

Recommended Next Steps

1. Confirm the GitHub list’s current contents.
2. Confirm the list and Roku client belong to the correct Pi-hole group.
3. Filter the Query Log to the Roku client.
4. Identify newly allowed advertising-related DNS requests when the home screen loads.
5. Evaluate potential domains individually.
6. Avoid blocking domains required for streaming or device functionality.
7. Commit verified changes to GitHub.
8. Run Gravity and test the result.
9. Document domains that cause unexpected behavior.

Important: DNS filtering may not remove every advertisement or the space reserved for advertisements on Roku’s home screen.

Do not promise that a particular domain will remove the remaining advertisements.

8. GitHub Training

The user is new to GitHub and wants to learn proper development and version-control practices while completing this project.

Topics already explained:

* Git versus GitHub.
* Repositories.
* Public versus private repositories.
* README files.
* Markdown.
* Commits and commit messages.
* Raw GitHub URLs.
* Branches.
* Pull requests.
* Reviewing changes.
* Merging.
* Deleting merged branches.
* Version history.

Most Recent GitHub Lesson

The user learned the purpose of feature branches and how they allow changes without immediately modifying the production main branch.

Example workflow:

Create branch
    |
    v
Edit blocklist
    |
    v
Commit changes
    |
    v
Open pull request
    |
    v
Review changes
    |
    v
Merge into main
    |
    v
Update Pi-hole Gravity

This workflow was explained conceptually. Completion of a real pull request has not been confirmed.

Future GitHub Lessons

* Practice creating a feature branch.
* Make a change and commit it.
* Open and review a pull request.
* Merge the changes.
* Understand merge conflicts.
* Revert an unwanted change.
* Learn GitHub Desktop.
* Clone a repository.
* Learn pushing and pulling.
* Introduce basic Git command-line operations.
* Explore optional GitHub Actions automation.

9. Security and Repository Guidelines

The repository is intended to contain public DNS blocking information.

Do not commit:

* Passwords or API tokens.
* Private keys or credentials.
* Full network configuration exports.
* Internal network diagrams containing sensitive information.
* Device identifiers or other unnecessary private data.
* Personal information.

Keep public documentation focused on blocklist management rather than detailed internal infrastructure.

Use separate private storage for full Pi-hole configuration backups.

10. Instructions for Future AI Agents

When continuing this project:

1. Read README.md and PROJECT_CONTEXT.md.
2. Inspect the actual repository contents before proposing modifications.
3. Distinguish confirmed behavior from assumptions.
4. Explain GitHub concepts in beginner-friendly language.
5. Provide sequential instructions.
6. Explain why each step matters.
7. Use feature branches for meaningful changes.
8. Review changes before merging into main.
9. Do not modify blocklists without authorization.
10. Verify DNS blocking after updating Gravity.
11. Avoid introducing domains likely to disrupt streaming services.
12. Update project documentation after important milestones.

11. Current Project Status

Completed or confirmed:

* GitHub-hosted Roku blocklist is being used with Pi-hole.
* p.ravm.tv was successfully blocked after updating the list.
* Basic GitHub concepts and branching workflows have been explained.

Not fully verified:

* Exact repository contents.
* Migration of every previously configured manual deny rule.
* Completion of a hands-on branch and pull request.
* Whether all desired domains are being blocked.

Outstanding:

* Roku advertisements remain visible.
* Continue learning GitHub through hands-on changes.
* Maintain and expand verified custom blocklists.
* Establish a repeatable backup and recovery process for Pi-hole settings.

12. Recommended Starting Point for the Next Agent

Begin by reviewing the current lists/roku.txt file and the project’s existing GitHub commit history.

Confirm the user’s current objective before making changes.

Continue from the existing repository rather than rebuilding the project.

Preserve the user’s preference for learning the process through guided, practical exercises.
