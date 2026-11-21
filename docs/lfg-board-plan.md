# Looking for a Story Weaver board (plan, not built)

Idea from Jason, 2026-11-20. Status: designed, nothing built. Jason liked the shape ("slick"); the open questions below are still his.

## The problem
The app only shows campaigns that already exist. A player who wants to play but does not want to run a game has no way to say so, and Story Weavers have no way to see demand.

## The idea
A "Looking for a Story Weaver" board next to the campaign list.

- A player posts a request: title, short pitch (the kind of game), tone tags, how often they can play, timezone, target table size (3 to 6), optional "I would bring N friends".
- Other players press **I'm in** on a post to show interest, with an optional one-line note (availability, new to TTRPGs). Interest is what makes a post easy for a Story Weaver to say yes to: "4 of 5 players waiting" beats a lone request. (This part was Jason's refinement.)
- A Story Weaver presses **I'll run this**. That creates a campaign pre-filled from the pitch and notifies everyone who said they are in, with the join code. Nobody is auto-added; people choose to join.
- The post is then marked taken and links to the campaign.

## Decisions made in the design talk (change them if Jason says so)
1. **Table size.** The poster sets a cap. At the cap the post shows "full", but later people can still join a waitlist so a good post does not die.
2. **Privacy of interest.** "I'm in" is soft interest, not a promise, and can be withdrawn in one click. Other players see only the count; the poster and the Story Weaver who takes the post see names.
3. **Abuse limits.** A few active posts per person (1 or 2), a few active "I'm in" signups per person. The board gets the same Report button as everything else and lands in the admin inbox. No emails or contact details on a post; all contact goes through the app (bell, whispers).
4. **Staleness.** Posts expire after 30 days, with a nudge to the poster at day 21 to keep or close it.
5. **Who responds.** Any logged-in user can press "I'm in" or "I'll run this"; do not gate hard.
6. **Group requests allowed** ("we are 3 friends who need a Story Weaver").
7. **Logged-out visitors.** Keep the board behind login, or show no counts on public pages (see the no-public-metrics rule in memory).
8. **Email verification.** Once `REQUIRE_VERIFIED_EMAIL` is on, posting and "I'm in" should require a confirmed address (use `backend/email_verification.py` `require_verified`).

## Build shape
Additive only, about the size of the reports feature, one session.

- Migration `047_lfg_board.sql`: `lfg_posts` (id, author_user_id, title, pitch, tags, frequency, timezone, target_size, status open|taken|expired|closed, campaign_id nullable, created_at, expires_at) and `lfg_interest` (post_id, user_id, note, created_at, unique on the pair). Plain SQL, safe to re-run.
- Models in `backend/models.py`; routes in a new `routes/lfg.py` (JWT plus object-level checks, registered in `backend/app.py` inside try/except); a board section and post modal on `static/campaigns.html`; reuse the report reasons and bell notifications; an expiry sweep (hourly worker or on read).
- Tests: interest count and privacy (non-owners never see names), per-user limits, expiry, taking a post notifies only the people who are in, reports reach the admin inbox, verified-email gate.

## Open questions for Jason
- Cap on how many posts one person can have open at once (suggested 2).
- Should taking a post auto-create the campaign, or only prefill the create form? (Suggested: prefill, so the Story Weaver reviews it.)
- Show the board to logged-out visitors at all? (Suggested: no.)
