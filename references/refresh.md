# Quarterly refresh

Runs as a scheduled task each quarter, or when someone asks to refresh the current-state page. It proposes changes; a person approves them.

1. Read the current-state page ("AI right now").
2. Check each watch-list source in `sources.md` for anything published since the last refresh. Search the web once per source with a tight query.
3. Draft changes in three groups:
   - **Add:** new lines, each one sentence, with a date and a named source. Only things that change what you'd tell a room.
   - **Update:** lines whose figures or status changed.
   - **Retire:** lines older than a year or overtaken. Move them to "Retired to history" rather than deleting them.
4. Test every proposed line against the four fallacies (idea 2). Note who is making the claim and whether they have a stake in it.
5. Flag anything that should change the foundations (the ten ideas, the timeline). Don't edit the foundations; list it for review.
6. Deliver the proposals as a list for approval. Don't edit anything until a person approves. After approval, update the Notion page and `references/current-state.md` with the same lines (commit the file to the public repo if there is one), change the snapshot date and note what changed.

Keep the page short. If a line needs a paragraph, it belongs in a Drive doc with a link.
