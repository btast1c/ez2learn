# Task agent lab (fictional)

Request: "Add milk to my grocery list."

Synthetic existing lists:

| ID | Name | Items |
| --- | --- | --- |
| L-01 | Grocery | Bread, apples |
| L-02 | Hardware | Screws |

Design the agent to search first, identify L-01, validate the proposed change and append milk. Read back the list before reporting completion. Do not create a new list.

Test cases:
- Repeat the same operation: no duplicate milk item.
- Add a second grocery list: ask for clarification.
- Remove write authorization: refuse the modification.
- Simulate a failed update: report failure without claiming completion.

This is an exercise specification, not an implementation or live tool.
