# CreatorKit – Project Plan and Flow

Dec 8, 2026 · @THE MAN

CreatorKit turns one idea or one long video transcript into a week of posts, scripts, hooks and captions, laid out on a content calendar.

## Scope

CreatorKit serves creators and social-media managers who need consistent output. The MVP covers the path from onboarding to a saved weekly calendar; the remaining features extend it.

| # | Feature | Phase |
| --- | --- | --- |
| 1 | Niche and goal onboarding | MVP |
| 2 | Daily idea generator from trends | MVP |
| 3 | Script and hook writer for reels / shorts | MVP |
| 4 | Repurpose a long video transcript or blog into multiple posts | MVP |
| 5 | Captions and hashtag suggestions | MVP |
| 6 | Content calendar with reminders | MVP |
| 7 | Brand-voice profile | Phase 2 |
| 8 | Thumbnail text ideas | Phase 2 |
| 9 | Manual analytics log with AI weekly review | Phase 2 |
| 10 | Flutter quick-capture notes for ideas | Phase 3 |

User stories: (1) a creator wants a week of ideas ready so that posting stays consistent; (2) a social-media manager wants one video repurposed into many posts.

## User-story flow

&#91;embedded content: user-story flow · 10 steps across 5 layers\]

Read top to bottom: the user acts in steps 1, 2 and 9; the shaded agent steps (4, 5, 6, 10) produce the content; MongoDB stores the calendar in step 7.

## Architecture and agents

The stack is fixed by the course brief: React web app, Flutter mobile app, Node + Express API, MongoDB, AWS deployment and CrewAI (or AutoGen) for the agents. The API never calls an agent inline; it creates a job, returns its id, and the UI polls or listens for completion.

| Agent | Input | Output |
| --- | --- | --- |
| Trend-scout | Niche, goal, platform | A list of post ideas for the week |
| Script-writer | One idea, brand voice | Hook, short script, call to action |
| Caption agent | Script | Caption and hashtags |
| Repurposer | Long transcript or blog text | Several post drafts cut from one source |
| Reviewer | Logged analytics, last week's posts | Weekly review with suggested changes |

| Layer | Tool | Responsibility |
| --- | --- | --- |
| Web | React | Onboarding, idea board, calendar, analytics log |
| Mobile | Flutter | Quick-capture notes, reminders |
| API | Node + Express | Auth, jobs, calendar CRUD, reminders scheduler |
| Agents | CrewAI, in a Python service | Crew per job type: plan, repurpose, review |
| Storage | MongoDB, S3 | Documents, uploaded transcripts |
| Hosting | AWS | API and agent service containers, S3 bucket |

## Data model and API

| Collection | Key fields |
| --- | --- |
| users | email, passwordHash, niche, goal, platforms |
| brandVoices | userId, tone, sample phrases, words to avoid |
| jobs | userId, type (plan, repurpose, review), status, input, result, progress |
| posts | userId, jobId, idea, hook, script, caption, hashtags, thumbnailIdeas, status |
| calendarEntries | userId, postId, scheduledAt, reminderAt |
| analyticsLogs | userId, postId, views, likes, comments, notes, loggedAt |
| notes | userId, text, createdAt (from Flutter capture) |

| Endpoint | Purpose |
| --- | --- |
| POST /auth/register, /auth/login | Account and token |
| PUT /profile | Save niche, goal and brand voice |
| POST /jobs | Start a weekly plan, repurpose or weekly review job |
| GET /jobs/:id | Poll job status and result |
| GET, PATCH /calendar | List entries, move or edit a post |
| POST /analytics | Log results for a post |
| POST /notes | Save a quick-capture idea |

## Build plan

Phases are proposed and sized by deliverable, not by calendar; set the dates once the project deadline is confirmed.

1. **Phase 1, foundation:** repositories, MongoDB schema, auth, onboarding screen, job queue and status endpoint. Done when a user can register, save a niche and goal, and create a job.
2. **Phase 2, plan generation:** Trend-scout, Script-writer and Caption agents wired into one crew; idea board and calendar screens. Done when one request returns a week of posts saved to the calendar (flow steps 1 to 8).
3. **Phase 3, repurposing:** transcript or blog upload to S3, Repurposer agent, multi-post output. Done when one transcript yields several drafts.
4. **Phase 4, personalisation and review:** brand-voice profile, thumbnail text ideas, analytics log, Reviewer agent (flow steps 9 and 10).
5. **Phase 5, mobile and release:** Flutter quick-capture and reminders, AWS deployment, testing, demo data and demo script.

## Risks and open questions

| Risk | Mitigation |
| --- | --- |
| Agent runs are slow and may time out inside one HTTP request | Job queue with polling; show progress per agent |
| "Trends" depend on live data the project may not have access to | Decide the source early (a free trends API or a curated niche list) and state it in the demo |
| Generated posts sound generic | Brand-voice profile passed into every agent prompt |
| Model cost and rate limits | Cache results per job; cap regenerations per user |

Open questions for the team leader: the project deadline, which social platforms to target first, and whether CrewAI or AutoGen is preferred for this project.
