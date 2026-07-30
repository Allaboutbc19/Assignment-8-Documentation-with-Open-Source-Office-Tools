# Docs Reflection — Static Files vs. Living Documents

Static files such as `.odt`, `.docx`, and `.pdf` are useful when a Business Analyst needs a formal baseline, a signed artifact, or a version that can be sent to stakeholders who do not use the project repository. They are also helpful for official approvals because the document can be exported, attached, and archived.

Living documents, such as Markdown pages in a repo wiki, Wiki.js, or BookStack, are better when requirements are changing often. They are searchable, easier to update, and easier to connect with user stories, test cases, diagrams, and meeting notes. Because Markdown is text-based, changes can be reviewed in Git, compared with diffs, and rolled back when needed.

For BA work, the best approach is usually both. The living document should be the working source of truth during discovery and delivery. Static files should be exported at key approval points, such as scope sign-off, baseline requirements approval, and release documentation.

I would use the Markdown wiki for everyday collaboration and traceability, then export formal Writer/PDF documents when stakeholders need a controlled review package. This balances flexibility with governance.

## AI Assist Note
A local LLM can help draft an outline or speaker notes, but the BA must refine the wording, remove unsupported claims, and verify that the final content matches the approved scope.
