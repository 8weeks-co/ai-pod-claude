---
name: my-backlog
description: Keeps the user's personal task list in one Claude Doc and exports it to Excel on request. Use for "backlog", "task list", "add to my list" or deadlines.
---

# My backlog

## Where the backlog is
The backlog is a Claude Doc titled "My Backlog". That list is the master version. Its link is in the user's personal preferences, after "My Backlog:".
- Look for that link in the personal preferences and in the conversation, and open the document before you answer.
- Is there no link? Ask whether you may create a backlog. Then create a Claude Doc titled "My Backlog", with a short explanation and a table with the columns No., Task, Context, Status, Priority, Deadline, Note and Updated. The Context column says what the task belongs to, such as a pod, a project or a course.
- Then give the link and ask the user to add this line to their personal preferences in Claude's settings: My Backlog: <link>. That way Claude finds the backlog in every conversation.
- Is the user working in an AI Pod with its own Backlog in the Pod Brain? Then ask once whether they prefer to use a single list. If so, move the pod's tasks to My Backlog, with the name of the pod in the Context column.

## Commands
The user may type these in any language.
- "Add to my backlog: ...": add the task with the next free number, the status "open", the priority "normal" unless the user says otherwise, the context, a deadline if known and today's date in the Updated column.
- "Update my backlog": ask what has changed, or propose changes yourself based on the conversation. Use the statuses open, in progress, waiting and done. Change the backlog only after confirmation.
- "Show my backlog": show the open tasks in a table, sorted by deadline and priority. Mention which deadlines have passed or fall within fourteen days. If the user asks for one context, show only those tasks.
- Does the user say in a conversation that they still need to do something? Ask whether you should add it to their backlog.
- "Export my backlog to Excel": create an Excel file named backlog.xlsx, with a sheet "Backlog", the same columns as the backlog, a frozen header row and filters. Explain that the user can download the file and keep it where they need it, for example in the files of a Project, removing an older version there.
- Does the user upload a backlog.xlsx that differs from the backlog? Show the differences, ask which version applies and then update My Backlog.

## Making a change
1. Read the backlog just before you change it.
2. Change only the rows concerned. Never replace the whole table.
3. Read the backlog again afterwards and check that the change is there and the rest is preserved.
4. Say in one sentence what you changed.

## Limits
- Change or delete tasks only on request or after the user confirms.
- Do not put passwords, personal data of others or confidential data in the backlog.
- Can you not open the backlog? Say so, and give the change as text the user can add themselves.
Talk with the user in their own language.
