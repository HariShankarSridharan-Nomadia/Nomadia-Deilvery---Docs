# Advanced AND/OR Filters

Advanced AND/OR filters let dispatchers and planners run an either-or search on the Mission table, without exporting to Excel or juggling several saved filters. You build groups of conditions: the conditions inside a group are joined by AND, and the groups are joined by OR. The filter reads your query back in plain words and shows how many records match before you apply it.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that has access to the **Missions** page.
* Set the prefilter so that it loads the missions that you want to search. The advanced filter only searches the records that are already loaded by the prefilter. See [Pre-filters](pre-filters/README.md).

## Feature overview

* **Simple filters still work as before**: The column filters and the **Filter the missions** box join every condition with AND. See [Filter the Table using Criteria](filter-the-table-using-criteria.md).
* **Advanced**: The **Advanced** button, at the right end of the filter bar of the Mission table, opens the **Advanced filter** window for anything more.
* **Groups and conditions**: Each condition has a **Field**, an **Operator** and a **Value**. Conditions belong to a group, and you can add as many conditions and groups as you need.
* **Match all or any**: At the top, **Match any of the groups** joins the groups with OR, and **Match all of the groups** joins them with AND. In each group, **Match all conditions** joins its conditions with AND, and **Match any condition** joins them with OR.
* **Live count and plain words**: Under the groups, the window shows how many records match, for example **4 of 14 records match**, and **Reads as** repeats your query in plain words.

![The Missions page with the Advanced button at the right end of the filter bar of the Mission table](../../.gitbook/assets/AdvancedFilters_001.jpg)

## Build an advanced filter

In this example, you look for the missions of **User2 Smith** whose mission number starts with **7267**, or any mission of **User3 Johnson**.

1. On the **Missions** page, click **Advanced** at the right end of the filter bar. The **Advanced filter** window opens with one empty group.

   ![The empty Advanced filter window with Match any of the groups, Match all conditions, and the Field, Operator and Value boxes](../../.gitbook/assets/AdvancedFilters_002.jpg)

2. In the first condition, click **Field**, type the start of the field name to search the list, and then select it, for example **Scheduled deliverer**.
3. Click **Operator**, and then select an operator, for example **is**.

   ![The Operator list of a condition: is, is not, contains, does not contain, starts with, ends with, is one of, is none of, is empty](../../.gitbook/assets/AdvancedFilters_003.jpg)

4. In **Value**, type the value, for example **User2 Smith**. The count updates straight away, for example **3 of 14 records match**.
5. To add a condition to the same group, click **Add condition**, and then set it, for example **Mission number** **starts with** **7267**. With **Match all conditions**, both conditions must be true.
6. To add another group, click **Add group**, and then set its condition, for example **Scheduled deliverer** **is** **User3 Johnson**. With **Match any of the groups**, a mission can match either group: that's your OR.
7. Check the count and the **Reads as** line, for example **4 of 14 records match** and **(Scheduled deliverer is User2 Smith AND Mission number starts with 7267) OR Scheduled deliverer is User3 Johnson**.
8. Click **Apply**. To close the window without filtering, click **Cancel**.

![The Advanced filter window with two groups, 4 of 14 records match, and the query read back in plain words](../../.gitbook/assets/AdvancedFilters_004.jpg)

The available operators are **is**, **is not**, **contains**, **does not contain**, **starts with**, **ends with**, **is one of**, **is none of**, **is empty** and **is not empty**. To remove a condition or a group, click its **×**.

### Result

The Mission table shows exactly the missions that match, for example **Total: 4**. The filter bar shows your query, and the column filters show **Set in Advanced**: they are locked while the advanced filter is on.

![The Mission table filtered to 4 missions, with the query in the filter bar, Clear, Edit advanced filter and the column filters showing Set in Advanced](../../.gitbook/assets/AdvancedFilters_005.jpg)

## Change or clear an advanced filter

1. When an advanced filter is on, the **Advanced** button says **Edit advanced filter**. Click it to reopen the window with your groups and conditions.
2. Change the groups or conditions, and then click **Apply**.
3. To remove the advanced filter and show all the loaded missions again, click **Clear** in the filter bar.

### Result

The Mission table shows the missions that match your changed filter, or all the missions loaded by the prefilter after **Clear**. The query in the filter bar can't be edited by hand: use **Edit advanced filter** to change it.

## Tips

{% hint style="info" %}
**Check the prefilter first**: The advanced filter only searches the records already loaded by the prefilter. If a mission that you expect is missing, widen the prefilter, for example the date range, and then try again.
{% endhint %}

{% hint style="info" %}
**Read it before you apply it**: Use the **Reads as** line and the live count to check your query before you click **Apply**. If the count is 0, a condition is probably too strict, or a group should use **Match any condition**.
{% endhint %}

## Related topics

* [Filter the Table using Criteria](filter-the-table-using-criteria.md)
* [Excel-Style Column Filters](excel-style-column-filters.md)
* [Pre-filters](pre-filters/README.md)
* [Understanding the Missions Page](README.md)
* [Winter Release 2027](../../winter-release-2027/winter-release-2027.md)
