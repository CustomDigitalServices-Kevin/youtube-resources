# Check access to a SharePoint HR site

Watch [Find Out Who Can Open Your SharePoint HR Site](https://youtu.be/e9Kh9o5fqB4)

Use this checklist as a site owner. The video uses a fictional HR communication site. Check your site type first. On a team site connected to a Microsoft 365 group, you cannot change the default permissions for "Everyone except external users".

## 1. Look at the list

- [ ] Open the site, click the gear, then "Site permissions".
- [ ] Expand the owners, members and visitors groups.
- [ ] Look for "Everyone except external users". New internal users join this group automatically.

## 2. Test one person

- [ ] In the same panel, click "Advanced permissions settings".
- [ ] Click "Check Permissions".
- [ ] Type the name of someone who should not have access, then click "Check Now".
- [ ] Write down the result ("None", "Read", "Edit") and the group that gives the access.

## 3. Remove the big group

- [ ] Confirm that the group grants unwanted access. Identify who still needs access and tell users before changing permissions.
- [ ] In "Site permissions", open the group that contains "Everyone except external users" ("Site visitors" in the video).
- [ ] Click the level under its name ("Read" in the video), then "Remove".
- [ ] Check the remaining entries. In the demo, "None" means the visitors list is empty.

## 4. Prove it

- [ ] In the same panel, click "Advanced permissions settings", then "Check Permissions".
- [ ] Type the same name and click "Check Now". In the demo the same account goes from "Read" to "None". If access remains, check which group grants it.
- [ ] Record the date, site, account and both results.
- [ ] Use "Share site" to add people who still need access by name. Check one of those accounts too.

## 5. Check the sensitive files

A file can have its own permissions. The site test alone cannot tell you who can read that file.

- [ ] Click the 3 dots next to the file name, then "Manage access". You get the people and groups who can open it.

## Sources

- [Default SharePoint groups](https://learn.microsoft.com/en-us/sharepoint/default-sharepoint-groups)
- [Permission levels in SharePoint](https://learn.microsoft.com/en-us/sharepoint/understanding-permission-levels)
