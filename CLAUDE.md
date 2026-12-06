
## Notes copied from Claude memory (2026-12-06)

## project_inkscape_layergroupmanager

The Inkscape extension the user calls "Layer Manager" is `LayerGroupManager`, located at:
`/home/william/.var/app/org.inkscape.Inkscape/config/inkscape/extensions/LayerGroupManager/`
(Flatpak Inkscape's per-user extensions dir.) Files: `layergroupmanager.py` + `layergroupmanager.inx`.

This is a **different project** from [[project-gimp-layer-manager]] (GIMP's plugin at
`~/.config/GIMP/3.2/plug-ins/layer-manager/`), same nickname, different app/codebase. When the
user says "Layer Manager" without naming the app, check context (GIMP vs. Inkscape task) before
assuming which one.

**Why:** Named ambiguously like the GIMP plugin; without this note the wrong project gets edited.
**How to apply:** For Inkscape layer/group extension work, go to this path. For GIMP, use the
plug-ins/layer-manager path instead.

**State 2026-10-06 (v1.5.0):** dialog gained Toggle Visible, Toggle Lock, Show All, Unlock All. All eight
dialog actions share one element set covering every element type (excludes root svg, defs, non-drawing
elements, tspans inside text). Tested from the command line only, not opened in Inkscape. Pre-change
backups in `~/.claude/backups/LayerGroupManager-20261006/`.

**v1.6.0 (2026-10-06, per user: "these layer functions should operate on the active element AND its
children"):** a selected element plus everything inside it is one unit in all actions. The "all but
selected" buttons leave the whole selected subtree alone; the toggles take the new state from the selected
element and apply that one state to it and all its descendants.

**Still open (user said they will revisit after using it a while):** ANCESTORS of the selection still
count as "others", so selecting an object inside a layer and hiding/locking all but selected hides/locks
that layer too. Not changed; do not apply a fix until the user asks.

**GOTCHA, fixed in v1.5.1 (2026-10-06):** Inkscape treats an element as locked whenever
`sodipodi:insensitive` is present, whatever its value (`sensitive = !value` on the raw string in
src/object/sp-item.cpp), so `insensitive="false"` is still LOCKED. Unlocking must remove the attribute;
"is locked" must test for presence. The extension used to write "false" on unlock (so Unlock all but
selected, Unlock All and Toggle Lock never unlocked anything). Files touched by the old version can
carry leftover `insensitive="false"` attributes; Unlock All now clears them.


## Index summary (moved from MEMORY.md 2026-10-08)

Inkscape "Layer Manager" ext (LayerGroupManager) at ~/.var/app/org.inkscape.Inkscape/config/inkscape/extensions/LayerGroupManager/; distinct from GIMP's same-nickname plugin; v1.5.1 2026-10-06 (unlock fixed: insensitive="false" still means locked, attribute must be removed) added Toggle Visible/Toggle Lock/Show All/Unlock All, all actions cover every element type; v1.6.0: selection + its descendants act as one unit in all actions; ancestors still count as "others" (open, user will revisit)

2026-10-31: v1.6.1, "Hide all but selected" fixed (user: "If an object is nested, its parent containers must remain visible"). It used to hide the selected object's own layers/groups too. Now the layers and groups above a selected object are shown (if hidden) and only things beside that chain are hidden; things inside the hidden ones keep their own setting. Panel tooltip updated (maps-edge-panel registry.py). Tested headless in both Pythons and through panel_run (same output). Backup ~/.claude/backups/hide-others-fix-20261031/. Committed and pushed 2026-10-31.
2026-10-31: v1.6.2, "Lock all but selected" fixed the same way (user approved): chain above a selected object is unlocked, only things beside it are locked. Tested both Pythons + panel_run. Pushed: LayerGroupManager 0642cff, maps-edge-panel 896b9f7 (tooltips). No Claude lines.
2026-10-31: v1.7.0, "Show all but selected" became "Restore recently hidden" (user request). Hide all but selected records the ids it hid in root attr data-maps-edge-hidden (added to across Hide runs) and writes flag file tempdir/maps_edge_hide_others_active; Restore (option still show_others) needs no selection, shows only recorded ids still hidden, clears attr + flag, says "Nothing to restore..." if no record. Restore does not re-hide layers/groups that Hide made visible. Tool Panel v1.8.0: Tool(enabled_flag=path) greys the button while the file is missing, rechecked every 500 ms in poll_focus; run/show_others.inx regenerated. The .inx dialog button cannot be greyed (Inkscape limit), only renamed. Tested both Pythons, panel_run, Xvfb greying. Backup ~/.claude/backups/restore-hidden-20261031/. Pushed: LayerGroupManager 82e64bd, maps-edge-panel 1f44f9c.
