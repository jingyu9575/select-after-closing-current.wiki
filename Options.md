## General

The rules here determine which tab are selected after the current tab is closed. To create a new rule, click the `+` button. Use the `↑` and `↓` button to move the rules, and the `⌫` button to delete a rule.

Each row represents a rule, with a *position* option and a *relation* option. For each row, the extension first looks for tabs that match the specified *relation* option:
* Tab: all other tabs are candidates
* Last accessed tab
* Parent tab: the tab that opens the current tab
* Sibling tab: tabs that shares the parent
* Child tab: tabs opened from the current tab
* Unread tab: tabs that haven't been accessed after loaded
* Unread child tab
* Unread sibling tab
* Pinned tab
* Unpinned tab

Then the extension chooses from the candidate tabs by the *position* option:
* First: the first (leftmost) one
* Left: the closet candidate at the left side
* Right: the closet candidate at the right side
* Last: the last (rightmost) one
* Left adjacent: Chooses the left adjacent tab if it matches, otherwise the rule is skipped
* Right adjacent: Chooses the right adjacent tab if it matches, otherwise the rule is skipped

For example, `First - parent tab` chooses the first (only) parent tab if it exists. (In this case `first` is greyed out since it can be ignored.) `Left - parent tab` only selects the parent tab if it is at the left of the current tab, otherwise the rule is skipped. `Left adjacent - parent tab` selects the parent tab if it is also the left adjacent tab. `Left - tab` and `Left adjacent - tab` have the same effect, as the `left` option prefers the closet candidate.

When multiple rules are specified, the extension tries them in order, until a successful match is found. The rules can also be filtered by the checkboxes:

* Skip hidden: Do not select hidden tabs. Useful to avoid going to inactive groups, with tab grouping extensions.
* Skip unloaded: Do not select unloaded/frozen tabs.

Shortcuts to close the current tab can be specified in the rules. 5 shortcut slots are available. When the shortcut is pressed, only the related rules are considered, so it is possible to set multiple shortcuts with different activation behaviors.

## Compatibility

### Operating mode

Firefox 57 introduced the new WebExtensions system with limited functionality. It always selects the right (or parent) tab after closing the current tab. The first version *v1* of the extension is only able to change the selection afterward, causing a flash and several undesired effects.

From version *v4*, the extension uses a new function in Firefox 65 to set the selection directly, fixing many issues. 

The default operating mode `mixed` uses both these methods to work on all Firefox 57+ versions. It is also possible to manually select the *v4* or *v1* method. The results should be the same on the latest Firefox, except for the flashing effects.

### Bug 1366290 mitigation (version 56 or earlier)

Firefox 56 is no longer supported. This option should be left unchecked.

### Fix incompatibility with switching to tab from the address bar

The *v1* mode is incompatible with tab switching from the address bar. This options disables the *v1* method when closing a empty tab. If a custom new tab is set by another extension, click the following button and grant the permission to read its address.

## Shortcuts

The key combinations of the 5 shortcut slots can be configured here. They can also be set on the built-in shortcut options page on the latest Firefox.

## Exclusions

Prevent the extension from selecting some pages. One address per line. 

Some tab grouping extensions offer an overview page for quick tab switching. If you allow this extension to switch between groups, but do not want it to go to the overview page, you can copy the page's address to this extension's "exclusions" list.