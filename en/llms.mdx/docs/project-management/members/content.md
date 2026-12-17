# Members and roles

- URL: https://revetw.github.io/cga-docs/en/docs/project-management/members
- Summary: Invite members to a project, what the four project roles can do, and removing members and leaving a project.
- Product: CodeGenApps (CGA)

## Overview [#overview]

This page explains how to invite colleagues to a project, the scope of permissions of each role, and how to remove members and leave a project. Project members have four roles:

| Role | Description |
| --- | --- |
| Owner | The person who created the project, with the highest permissions |
| Admin | Can manage members and settings |
| Editor | Can edit and deploy |
| Viewer | Can only view |

<Note title="Different from the roles of end users">
  The roles here are the roles of the **development team** in the console. The users of your application (`admin` / `user` and so on) are stored in the `roles` table of the project database, see [Roles and permissions](/docs/auth/roles).
</Note>

## What each role can do [#what-each-role-can-do]

| Operation | owner | admin | editor | viewer |
| --- | :-: | :-: | :-: | :-: |
| View tables, data (read-only) and sites | ✓ | ✓ | ✓ | ✓ |
| Save a schema, deploy dev | ✓ | ✓ | ✓ | |
| Create and modify workflows and SQL APIs | ✓ | ✓ | ✓ | |
| Deploy and roll back sites | ✓ | ✓ | ✓ | |
| Delete sites | ✓ | ✓ | | |
| Invite members | ✓ | ✓ | | |
| Change member roles | ✓ | ✓ | | |
| Revoke invitations, remove other members | ✓ | | | |
| Delete the project | ✓ | | | |
| Change OAuth sign-in settings | ✓ | ✓ | | |
| Change CORS, regenerate the JWT secret, adjust token lifetimes | ✓ | ✓ | | |
| Generate the webhook signing secret | ✓ | ✓ | | |
| Switch a workflow's permission mode, limit which roles can call it | ✓ | ✓ | | |
| Set "who can call directly" for a connector | ✓ | ✓ | | |
| Create, download, restore and delete backups | ✓ | ✓ | | |
| Generate the public API Key | ✓ | | | |
| Confirm changes in production that **delete data** | ✓ | | | |

In addition, data management calls the project API with your role: owner, admin and editor act as `admin`, and a **viewer uses a read-only role** (it can read all data; the console hides write operations such as add, edit, delete and import, and the SQL Console is read-only too). See [Projects and environments](/docs/project-management).

Console members (the development team) and the users of your application are **managed separately**: accepting an invitation only adds a console member and does not create an account in the project's `users` table.

## Inviting a member [#inviting-a-member]

<Steps>
<Step>

### Open member management [#open-member-management]

Go to "Member management" in the project settings and press "Invite member".

</Step>
<Step>

### Fill it in [#fill-it-in]

Enter the person's **email** and assign a role (admin, editor or viewer).

</Step>
<Step>

### They accept [#they-accept]

After they sign in, they see "Invitation to join a project" in the "Invitations" list and press "Accept" or "Decline".

</Step>
</Steps>

- "Member management" lists the members (avatar, name, email, role) and the **pending invitations**, and a pending invitation can be **revoked** (only the owner can revoke it; the invitee can also decline it themselves).
- Only the owner and admins can invite members.

<Important title="Plan limits">
  Inviting members needs a plan that supports it: **the Free and Hobby plans cannot invite members** (the invite button is disabled with an upgrade prompt, and the backend blocks it as well). Pro and above can invite. See [Plans and billing](/docs/project-management/plans-and-billing).
</Important>

## Changing a member's role [#changing-a-members-role]

The owner and admins can change a member to admin, editor or viewer in "Member management". You **cannot** change the owner, cannot change yourself, and cannot set a member as owner.

## Removing members and leaving [#removing-members-and-leaving]

- Only the **project owner** can remove other members.
- Every member can **leave the project** themselves: press Leave in "Enterprise settings → Member management → Projects I joined".
- The owner **cannot leave** the project. To end a project you can only delete it.

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title='There is no "Invite member" button, or it says you are not the project owner?'>

Only the owner and admins can invite members. Revoking invitations and removing other members can only be done by the owner.

</Accordion>
<Accordion title="The other person did not receive the invitation?">

Invitations are bound to an email. The other person must sign in with the account of that same email before they see it in the "Invitations" list.

</Accordion>
<Accordion title="Saving a schema or deploying is refused?">

Your role may be viewer. Ask the owner or an admin for editor or a higher role.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Projects and environments](/docs/project-management)
- [Project settings](/docs/project-management/settings)
- [MCP and Skill](/docs/mcp-and-skill)
