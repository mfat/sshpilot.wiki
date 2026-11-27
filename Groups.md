# Groups

Groups let you organize your connections into folders in the sidebar. Groups can be nested to create a hierarchy, colored for visual clarity, and reordered by drag and drop.

---

## Creating a Group

1. Click the **New Group** button in the sidebar header
2. Type a name
3. Optionally pick a color
4. Click **Create**

The new group appears at the bottom of the sidebar.

---

## Adding Connections to a Group

**Drag and drop:**
- Drag a connection from the sidebar onto a group header
- The group highlights to show it is a valid drop target

**Right-click:**
- Right-click a connection
- Select **Move to Group** and choose the group

**Edit dialog:**
- Open a connection's edit dialog
- Set the **Group** field

---

## Nested Groups (Subgroups)

Groups can contain other groups, creating a tree structure.

### Creating a subgroup

1. Drag a group header onto another group header
2. The dragged group becomes a subgroup of the target

You can also drag a group into a gap inside another group's tree (see Drag and Drop below).

### Ungrouping a subgroup

- Right-click the subgroup header
- Select **Ungroup**
- The subgroup moves to the top level

Dragging a subgroup to the sidebar root also ungroups it.

---

## Group Colors

Every group can have its own color. Colors help you visually distinguish groups at a glance.

### Setting a color

1. Right-click the group header
2. Select **Edit Group**
3. Click the color button and pick a color
4. Click **Save**

### Color display modes

Choose how group colors appear in the sidebar in **Settings → Appearance → Group Appearance → Sidebar Group Colors**:

| Mode | Description |
|------|-------------|
| **Colored Grips** | The row's drag grip is drawn in the group's color (default for new installs) |
| **Colored Rows** | The entire group header row gets a colored background |
| **Color Badges** | A small colored badge appears next to the group name |
| **Accent Bars** | A thin colored bar appears on the left edge of the row |
| **Color Dots** | A small colored dot appears next to the group name |
| **Colored Text** | The group name is written in its color |

With **Colored Grips** and **Settings → Sidebar → Display Drag Handles** turned off, the color shows as dots instead.

### Color settings

Also in **Settings → Appearance → Group Appearance**:

| Setting | Description |
|---------|-------------|
| **Use Group Color for Child Rows** | Apply the group's color to its connections and subgroups |
| **Show Group Color in Tabs** | Show the group's color badge in terminal tabs |
| **Use Group Color in Terminals** | Use the group's color as the terminal background |

---

## Row Style

**Settings → Sidebar → Row Style** draws rows as **Cards** or **Flat**. **Sidebar Mode → Compact** shows a title-only flat list.

---

## Drag and Drop

You can reorder groups and move connections between them by dragging.

### What you can drag

| Dragging | Drops onto | Result |
|----------|-----------|--------|
| Connection | Group header | Connection moves to that group |
| Connection | Between groups | Connection is placed at that position (ungrouped) |
| Group header | Between groups | Group is reordered |
| Group header | Another group | Group becomes a subgroup |

### Rules

- You cannot drop a group onto itself or one of its descendants
- Tag groups (virtual groups from tags) cannot be dragged or reordered
- Dragging a subgroup to the sidebar root ungroups it

---

## Right-Click Menu

Right-click a group header for these actions:

- **Edit Group** -- change name and color
- **Set Login Profile…** -- assign a [Login Profile](Login-Profiles) inherited by connections in the group
- **Open in Split View** -- open all connections in a split view
- **Run Command** -- execute a command on all connections in the group
- **Ungroup** -- move to the top level (nested groups only)
- **Delete Group** -- remove the group (connections are kept, just ungrouped)

---

## Group Login Profiles

You can link a [Login Profile](Login-Profiles) to an entire group so that every server in that group shares the same authentication settings (username, keys, passwords, agent options):

1. Right-click the group header in the sidebar
2. Select **Set Login Profile…**
3. Choose a profile from the dropdown
4. Review the member connections:
   - Connections inheriting settings or with no explicit profile are checked by default.
   - Connections that already have an explicit profile assigned remain unchecked by default to protect deliberate per-server settings.
5. Click **Save**

### How Inheritance Works

- **Automatic propagation:** Connections in the group automatically inherit the profile's authentication settings and username.
- **Subgroups inherit:** Nested subgroups inherit the parent group's login profile unless the subgroup configures its own profile.
- **Explicit overrides:** An explicit login profile assigned directly to an individual connection always overrides the group's profile.
- **Detaching:** If you clear a group's profile, member connections keep their current settings intact.

---

## Middle-Click

- **Middle-click a group** -- opens all connections in that group, each in a new tab

---

## Tips

- **Colors propagate**: Turn on "Use Group Color for Child Rows" to color an entire branch of your hierarchy with one color
- **Quick access**: Middle-click a group to open all its servers at once
- **Nesting limit**: There is no limit to nesting depth, but 2-3 levels is usually enough
- **Group Profiles**: Assign a login profile to your cloud or project groups so newly added servers are immediately ready to connect

---

## Next Steps

- [Login Profiles](Login-Profiles) -- Reusable authentication bundles
- [Connections](Connections) -- Managing and organizing servers
- [Sidebar](Sidebar) -- Connection list modes and appearance
