# Pi-hole Blocklists

Custom DNS blocklists maintained in GitHub and used by my Pi-hole server.

## Purpose

This repository provides a centralized location for managing custom DNS blocking rules.

The lists can be downloaded by Pi-hole and restored to a replacement device if needed.

## Available Lists

| List | Description |
|---|---|
| `lists/roku.txt` | Roku advertising domains |

## How to Use

1. Open Pi-hole's web interface.
2. Navigate to Lists.
3. Add the raw GitHub URL for the desired list.
4. Assign the list to the appropriate Pi-hole group.
5. Run Update Gravity.

## Maintenance

Changes are tracked using GitHub commits. New domains should be verified before adding them.

## Recovery

Restore the Pi-hole configuration from a Teleporter backup and run Update Gravity to retrieve the latest lists.
