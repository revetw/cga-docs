# Backups and restore

- URL: https://revetw.github.io/cga-docs/en/docs/project-management/backups
- Summary: Automatic snapshots, manual backups, downloads and restores of the project database, and the retention rules of each plan.
- Product: CodeGenApps (CGA)

## Overview [#overview]

Database backups let a project return to an earlier state after you delete data by mistake or deploy a problematic change. This page explains the types of backups and the retention rules of each plan, and how to restore a whole environment, a single table or files. The "Backups and restore" page in the console manages the backups of the currently selected environment (development or production). When you restore a whole environment, both the data and the table structure return to the state at backup time, and the API is redeployed.

| Backup type | When it is created |
| --- | --- |
| Before-table-change snapshot | Created automatically before a schema change is deployed |
| Daily snapshot | Created automatically every day at 02:00 early morning (Taiwan time) |
| Manual backup | When you press "Create backup" (only manual backups can be deleted) |
| Pre-restore snapshot | Before every restore, the current state is backed up automatically first |

## Rules by plan [#rules-by-plan]

| Item | Free | Hobby | Pro | Business |
| --- | --- | --- | --- | --- |
| Before-table-change snapshot | Only the latest 1 is kept (restorable) | Created (the count follows the list on the "Backups and restore" page) | Same as left | Same as left |
| Daily snapshot retention | None | 7 days | 14 days | 30 days |
| Manual backups | None | 3 | 10 | Unlimited |
| Download backup files | No | Yes | Yes | Yes |

<Note title="The product's Plans page is authoritative">
  The numbers come from the plan descriptions in the console and may change. See [Plans and billing](/docs/project-management/plans-and-billing).
</Note>

## Who can do what [#who-can-do-what]

| Operation | owner / admin | editor / viewer |
| --- | :-: | :-: |
| View the backup list | ✓ | ✓ |
| Create, delete, download, restore | ✓ | |

A download takes away all data and a restore overwrites existing data, so both are limited to owners and admins.

## Restoring [#restoring]

<Steps>
<Step>

### Choose a backup [#choose-a-backup]

Go to "Backups and restore" and choose the backup you want to restore from the list.

</Step>
<Step>

### Confirm the restore [#confirm-the-restore]

The system first creates a "pre-restore snapshot" automatically, then returns the data and table structure to the state at backup time and redeploys the API.

</Step>
<Step>

### Wait for it to finish [#wait-for-it-to-finish]

While the project is building, deploying or restoring, you cannot do these operations again at the same time (it returns `409`, with a message that the project is busy). When it finishes, check the data and the API.

</Step>
</Steps>

<Important title="A restore overwrites current data">
  After a restore, data written after the backup time is gone (though you can still restore back to it from the pre-restore snapshot). For production, confirm the scope of the impact first.
</Important>

## Restoring only one table [#restoring-only-one-table]

When you do not want the whole project to go back in time, you can restore **the data of just one table**:

- The table structure is untouched and the API is **not redeployed**.
- A "pre-restore snapshot" is still created automatically first.
- If that table's columns differ from those at backup time, or other tables reference rows that would be deleted, the system **cancels the restore and leaves the data as it was**.
- The backup page shows the result of the latest single-table restore, with the reason if it failed.
- It is limited to owners and admins as well.

## Restoring files [#restoring-files]

In the "Files" tab of the backup page, files that were **deleted or overwritten** can be restored to an earlier version (same path and URL). Only paid plans have it (Free does not): within 7 days on Hobby, 14 days on Pro and 30 days on Business. The actual number of days follows the backup page and the Plans page.

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title='There is no "Create backup" or "Download"?'>

The Free plan has no manual backups or downloads, and your project role must be owner or admin. See the rules above.

</Accordion>
<Accordion title="A restore is blocked?">

The project is building, deploying, or another restore is in progress. Wait for it to finish and try again.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Plans and billing](/docs/project-management/plans-and-billing)
- [Saving, checks and deployment](/docs/schema-designer/save-and-checks)
- [Members and roles](/docs/project-management/members)
