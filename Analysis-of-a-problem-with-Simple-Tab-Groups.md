**Update**: This issue is promptly fixed in Simple Tab Groups by Drive4ik.

---

This extension has a problem when used with another extension "Simple Tab Groups" by Drive4ik.

From the [bug report](https://addons.mozilla.org/firefox/addon/select-after-closing-current/reviews/1208712/):

> When I switch from group A to group B and then right away close active tab in this B group - I am switched back to A group. That works like it should be: last active tab becomes that one in A group.
> 
> But if I switch back to group B again - then any active tab from A "moves" to group B.

### Steps to reproduce

1. Change this extension's settings to "last accessed tab" first.
2. In a window, create tab 1-1 in group 1. Then create tab 2-1 and tab 2-2 in group 2.
3. Switch to tab 1-1. Then switch to tab 2-2 from the Simple Tab Groups button.
4. Close tab 2-2. Tab 1-1 should be activated. 
4. From the Simple Tab Groups button, switch between group 1 and 2. Both group has tab 1-1 now.

### Observations

1. The Simple Tab Groups panel shows that group 2's tab count is still 1, which means tab 1-1 does not belong to group 2 in that extension's logic.
2. If the user switches to tab 2-1, and then switches to group 1, the problem will stop.

### Possible causes

**Note**: the following sections are based on my readings of Simple Tab Groups's code. They are not verified and may be incorrect.

When this extension activates tab 1-1, Simple Tab Groups receives the activation change event, and [marks](https://github.com/Drive4ik/simple-tab-groups/blob/1f4a9b7641b741a61c5446c5bc67f4a6fc83bc75/addon/src/background.js#L888) all the tabs in the current group inactive, except the target tab. However in this case, the target tab 1-1 is not in the current group, so all the tabs in group 2 are marked inactive.

When switching to group 2 later, Simple Tab Groups finds no active tab, so it will not [activate](https://github.com/Drive4ik/simple-tab-groups/blob/1f4a9b7641b741a61c5446c5bc67f4a6fc83bc75/addon/src/background.js#L743) any tab. Normally it is not a major problem; Firefox will activate an unspecified tab.

At the time of writing, Simple Tab Groups utilizes a technique to reduce flashing. A temporary blank tab is created first as the active tab, and then the tabs in group 2 are restored. Following that, The originally active tab is activated again, and finally the temporary blank tab is removed. This alone also has no compatibility problem, since the temporary blank tab is deactivated before removed, which does not trigger Select After Closing Current.

However, when these two behaviors of Simple Tab Groups happen together, they lead to problems with Select After Closing Current. No tab in group 2 is marked active, so after the creation of the the temporary blank tab, no tab gets activated. Then the still active temporary tab is closed, triggering Select After Closing Current. This extension decides to activate tab 1-1 as the last accessed tab. Simple Tab Groups [does not act](https://github.com/Drive4ik/simple-tab-groups/blob/1f4a9b7641b741a61c5446c5bc67f4a6fc83bc75/addon/src/background.js#L634) on this activation change, probably related to the [delays](https://github.com/Drive4ik/simple-tab-groups/blob/1f4a9b7641b741a61c5446c5bc67f4a6fc83bc75/addon/src/background.js#L772) in the code (Select After Closing Current sends the activation without any delay since v2.0). The end result is that tab 1-1 is activated and therefore unhidden, shown together with the tabs in group 2.

### Suggested fix

I think this problem is difficult to fix within Select After Closing Current, because when it happens, all the extension sees is that a blank current tab gets closed. Adding an option to avoid selecting hidden tabs may workaround this issue, but it does not work if the user explicitly want to go to the hidden last-accessed tab on normal occasions.

Instead, I think it would be better to address this issue in Simple Tab Groups, by disabling the behavior to mark all the tabs inactive when activating a tab in another group.