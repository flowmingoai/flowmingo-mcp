---
name: find-candidates
description: Find jobs, hiring projects and candidates in Flowmingo. Use when the user asks which jobs are open, how many applications sit at each pipeline stage, who is at a stage, who still has an assessment to complete, or for a candidate's contact details.
---

Use the Flowmingo connector's read tools. They never change anything, so there is nothing to confirm.

1. **Find the job.** If the user names a job or project, find its id with `list_projects` or `list_job_posts`; two can
   share a title, so if more than one matches, ask which. If they name none, say which open jobs exist and ask, unless the
   question is about all of them.
2. **Counts.** `hiring_overview` gives how many applications sit at each stage and how many assessments of each kind are
   completed or still open. Quote its numbers as they are and say what was counted.
3. **Who is where.** `list_pipeline` lists applications with their stage, newest first; filter it by project, job post or
   stage. `list_stages` names a project's stages. `list_upcoming_interviews` lists who was invited to an assessment and has
   not completed it yet.
4. **One person.** Look a person up with `list_candidates` and their exact email address, then read their contact details
   and CV link with `get_candidate`. Use the name only when the user needs it.
5. **Report** in plain words; don't paste raw tool output. This connector never returns assessment results or scores, so
   never present the order of a list as a ranking of candidates.

End with what the user might do next (invite, move a stage, tag), and leave doing it to the act-on-candidates skill.
