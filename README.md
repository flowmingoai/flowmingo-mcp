# Flowmingo plugin for Claude

Search your [Flowmingo](https://flowmingo.ai) hiring pipeline and keep its records up to date from a conversation with
Claude. Flowmingo is a free AI hiring platform: AI interviews, CV screening, skills tests and an applicant tracking board.

The plugin connects Claude to Flowmingo's records connector at `https://mcp.flowmingo.ai/mcp/records` and adds two
skills. The server is hosted by Flowmingo; this repository holds no server code.

## What you need

A Flowmingo company account (free) and a Flowmingo API key, which an Owner or an Admin creates in Flowmingo under
**Integrations → API Keys**. Tick **Read hiring data** and **Read candidates**; add **Manage pipeline** and **Invite
candidates** for the actions.

## Sign in

The first time Claude uses the connector, it opens a Flowmingo page where you paste your API key. Claude never receives
the key.

Verify it works: ask *"list my open jobs."*

## What Claude can do

- **Find:** job posts, hiring projects, assessments and stages; how many applications sit at each stage; who is at a stage,
  newest first; who still has an assessment to complete; a candidate looked up by exact email, with contact details and CV
  link.
- **Keep the records, with a person's approval:** invite candidates to an assessment, move them between stages, remove
  applications from a project, pause an invitation's reminders. Anything that emails a candidate, and every removal, waits
  until a person approves it at a signed-in Flowmingo link; Claude cannot approve it, and a yes typed in the chat does not
  count.
- **Small reversible changes:** tags, and stage moves that email nobody, previewed first and undoable for 24 hours; an
  invitation scheduled for later can be cancelled before it goes out.
- It never reads or produces assessment results, scores, rankings or shortlists, and it cannot rate or reject candidates.

Everything is scoped to your organisation. Flowmingo, including this connector, is free on every plan.

## Tools

| Group | Tools |
| --- | --- |
| Find | `whoami`, `list_projects`, `get_project`, `list_job_posts`, `get_job_post`, `get_job_post_publication`, `list_interview_sets`, `list_stages`, `list_upcoming_interviews`, `get_candidate`, `list_candidates`, `list_pipeline`, `hiring_overview` |
| Keep the records | `invite_candidates`, `cancel_scheduled_invite`, `pause_invitation_reminders`, `move_application_stage`, `remove_application`, `tag_candidate` |
| Follow a change | `change_status`, `cancel_change`, `undo_change` |

## Skills

| Skill | Use it to |
| --- | --- |
| `find-candidates` | find jobs, hiring projects and candidates: open jobs, applications per stage, who is at a stage, who still has an assessment to complete, a candidate's contact details |
| `act-on-candidates` | invite candidates, move them to another stage, remove them from a hiring project, tag them, cancel or pause an invitation, check or undo a change |

## Security and privacy

- Claude only ever holds short-lived access, never your API key. To cut Claude off, delete the API key you signed in with,
  in Flowmingo under **Integrations → API Keys**.
- Data is scoped to your organisation: Claude can never see another company's data.
- Every request is Origin-checked, and each session is bound to the API key that opened it.
- [Privacy policy](https://flowmingo.ai/privacy-policy) · Support: contact@flowmingo.ai

## License

MIT, see [LICENSE](LICENSE).
