---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.1
tags:
---

# Bucket RT5 — Launch & outreach

**Track:** RT — Reach & trust · **Size:** S to build, then ongoing · **Owner:** the pipeline builds the kit; Mason, John-Michael and Levi do the rest
**Needs:** a live site for everything except the kit. **Feeds:** EV6 and EV5 (permission from sources), CM1 (claims), RT3 (subscribers).

# Context

Implements [[Initial Project Implementation Outline]] bucket RT5 and milestone M3. Two parts:

- **One thing to build:** the listing kit. A venue or group we list gets a badge, a QR code and a card to print, all pointing at its page.
- **The plan people carry out:** the go-live checklist, a soft launch with friends, a first message for each audience, a Reddit policy, and a tracker.

# Status

- **Built:** nothing of the kit. The pages it points at exist: venue and organization profiles, the 18+ gate, and "Listings you manage" for people with an approved claim.
- **Left:** one thing to build, the listing kit, which is now the last slice of RT4 Phase 1.
- **The messages below are first drafts** for Mason to change. None has been sent.
- **Waits on Mason:** everything in [[#Your steps]]. Nothing there blocks the build.

# What the code does today

Checked against the source on 12/22/2026.

- **QR codes:** nothing can make one. honuware has no QR code, and no package in `ui/package.json` does either. RT4 Phase 1 adds one small package.
- **Page addresses:** an organization's page is `/guide/orgs/<slug>`. A venue's is `/guide/venues/<slug>`, and `/guide/venues/by-id/<id>` leads there even after the slug changes. `Feedback::ListingTargetHelper::PublicPath` returns both kinds.
- **Services, health ones included,** have no page of their own. They all share `/guide/services`.
- **The badge's look:** the site's name comes from `/api/site_info`, "CommunityFinder" today. The kit reads it, so it says "Beyond the Freeze" once that name is set.

# Scope

**In:** the kit for venues and organizations, and the launch plan.

**Out:**
- a kit for services, health or not (pin-down 2);
- counting scans or badge clicks: the site tracks nobody;
- a "claimed" or "verified" badge: CM1 OQ6 decided there's no public one;
- sending outreach from the site: people send these messages from their own mail;
- paid placement of any kind.

# Design pin-downs

1. **"Listed on", never "recommended by".** The badge states a fact. Listings are free and editorial, and the badge must not look like an award.
2. **No kit for health listings.** A code on a clinic's counter would link the person scanning it with a health service. Services have no page of their own to point at anyway.
3. **18+ listings get the same kit.** The badge and card never say "18+", so a card on a counter gives nothing away. The code leads to the listing's page, which asks before showing anything. The kit's own page is behind the same question.
4. **Closed and moved listings get none.**
5. **The badge loads nothing from us.** The snippet carries the picture inside it, so a venue's visitors never contact our server unless they click.
6. **Codes keep working.** A printed venue code uses the by-id address, which survives a renamed slug.

# Implementation plan

*The listing kit is built in [[Bucket RT4 — SEO & AI surface]] (Phase 1, slice 4).*

# Go-live checklist (milestone M3)

Each line names what delivers it. Work down the list: the site isn't announced until **Must have** is done.

## Must have

| What | Delivered by |
|---|---|
| The domain is bought and points at the site | Mason |
| Up to date with honuware, sign-in security fix included | PL5 Phase 3 |
| The built site has been walked end to end | PL5 Phase 3 |
| The Beyond the Freeze name, look and home page | RT1 Phase 2 |
| About, listing policy, privacy and terms pages | RT2 Phase 1 |
| The lawyer has read them | Mason, from RT2 |
| People can download and delete their data | RT2 Phase 1 |
| 18+ events are marked and gated | EV7 Phase 1 |
| A release build, and production configured | PL2 Phase 1 |
| Mail from our own domain; a new account's verification email reaches a Gmail inbox | PL2 Phase 1, then Mason |
| Sign-in and forms are rate limited | PL3 Phase 1 and PL5 Phase 2 |
| Backups run, and one has been restored | PL3 Phase 1 |
| The registries are loaded: sources, venues, groups, services | GD4 Phase 2 and GD4 Phase 3 |
| Feeds import every night | EV6 Phase 1 |
| Two weeks or more of real, checked events | the curators |
| The first nightlife pages are read and published | GD5 Phase 1, then a curator |
| Page titles, sitemap and robots.txt | RT4 Phase 1 |
| No sample data is on the production site | whoever deploys |

## Good to have

| What | Delivered by |
|---|---|
| Newsletter signup is open | RT3 Phase 1 |
| Listing kits are on | RT4 Phase 1 |
| The share picture looks right in a text message | RT4 Phase 1 |
| Visitor counts that track nobody | PL3 Phase 1 |
| Health, New to Seattle and Freeze pages are published | GD6, GD7 and GD8 |
| The restyle has reached every page | RT1 Phase 2 |

## On the day

1. Open the site on a phone that has never seen it, on mobile data. Read the home page, tonight's events and one venue.
2. Make an account, verify it, submit an event, and approve it as a curator.
3. Send a report from a listing, and check it reaches the queue.
4. Turn on the switches you want: newsletter signups, listing kits.
5. Send the soft-launch message below to the first ten people.

# Soft launch

**Week 1: ten friends.** People who go out in different circles: a bar regular, someone in a league, someone new to town, someone sober, someone on the Eastside, someone over 50. Ask each for ten minutes, on their own phone.

**Give them these, and watch without helping:**
1. "It's Friday. Find something you'd actually go to."
2. "Find a group you could join that meets every week."
3. "You just moved here. What would you read first?"
4. "Something on this page is wrong. Tell us."

**Then ask:**
- What's missing that you know about?
- Was anything wrong or out of date?
- Would you open this again next week? What for?
- Who should see it next?

**Write down** each wrong fact, each missing place, and anywhere they got stuck. Fix wrong facts the same day.

**Go on to Week 2 when:** no wrong fact is open, nobody got stuck on the first task, and at least six of the ten say they'd come back.

**Week 2: the places we list.** Send the venue and group messages below, five a day, so there's time to answer. Expect corrections: each one is worth more than a thank-you.

**Week 3: the other publishers,** then Reddit. The first newsletter goes out by the end of the second week.

# The messages

First drafts, in full. Change `{braces}` before sending. Send each one by hand, from a person, to one place at a time. Follow up once after a week, then stop.

Every message says who's behind the site. It isn't optional: Knotty Yoga is listed on it too.

## Friends (soft launch)

> Hey {name}! I've been building something and I'd love ten minutes of your honesty.
>
> It's called Beyond the Freeze. It's a guide to gay Seattle and King County: what's on, where to go, and which groups to join if you want to see the same faces twice. {link}
>
> Open it on your phone and find something you'd actually go to this weekend. Then tell me what's missing, what's wrong, and where you got stuck. Wrong is the most useful one.
>
> Please don't post it anywhere yet. I want to fix what you find first.

## Venues

> Subject: {venue} is on Beyond the Freeze: is this right?
>
> Hi {name or "there"},
>
> I'm Mason. I run Knotty Yoga, and with a few friends I've started Beyond the Freeze, a free guide to gay Seattle and King County.
>
> {venue} is listed here: {link}
>
> Could you take a minute to check it? If the hours, the crowd or the nights are wrong, reply to this and we'll fix it, or press "Is this yours? Claim it" on the page to send changes yourself.
>
> Listings are free and always will be. Nobody can pay to be listed or to rank higher, and that includes my own studio.
>
> If you'd like it, there's a badge for your website and a QR code card for the door here: {kit link}
>
> If you'd rather not be listed, tell me and we'll talk about it.
>
> Thanks,
> Mason

## Venues whose events list we read (EV6)

For the Squarespace venues in [[Bucket EV6 — Structured feed import]]. It's a courtesy, not a request.

> Subject: We're listing {venue}'s events
>
> Hi {name or "there"},
>
> I'm Mason, from Beyond the Freeze, a free guide to gay Seattle and King County. I also run Knotty Yoga.
>
> We'd like people to find your nights, so our site reads the public events list on {website} about once a day and links each event back to your page for details and tickets. Here's how it looks: {link}
>
> You don't need to do anything. If something shows up wrong, or you'd rather we didn't, reply with one line and we'll stop the same day.
>
> Thanks for doing what you do,
> Mason

## Groups, leagues and choruses

> Subject: Helping people find {group}
>
> Hi {name or "there"},
>
> I'm Mason. With a few friends I've started Beyond the Freeze, a free guide to gay Seattle and King County. I also run Knotty Yoga.
>
> The part I care about most is the groups that meet again and again, because that's how people here make friends. {group} is one of them: {link}
>
> Three quick questions:
> 1. Is what we say right?
> 2. What should a nervous first-timer know? Who do they look for, and what do they bring?
> 3. Do you keep a public calendar we could read, so your dates stay right without extra work for you?
>
> There's a badge and a QR code for flyers here if they're useful: {kit link}
>
> Thanks,
> Mason

**Add for a group whose calendar we asked about in EV6:**
- **Queer Mountaineers:** "Do you keep one calendar for all the gym nights? It would save us following seven gym booking pages."
- **Seattle Quake:** "Is there an address for your team calendar that a calendar app can subscribe to?"
- **OutLoud, Queer City Sports, ECSA:** "Your schedule is on LeagueApps. Would you share a read-only key for it?"

## Event producers

> Subject: Listing {event}
>
> Hi {name},
>
> I'm Mason, from Beyond the Freeze, a free guide to gay Seattle and King County. I also run Knotty Yoga.
>
> We'd love to list {event}. The quickest way is our form, which takes a few minutes and handles repeating dates: {submit link}. A person reads every one before it goes up.
>
> The form is the only way we take listings, so nothing gets lost in someone's inbox. If you run a regular night, you can claim it and send changes whenever they come up.
>
> It's free, and we link to your tickets, not ours.
>
> Thanks,
> Mason

## Sapphie Taffy

> Subject: Your recurring events page, and a thank-you
>
> Hi,
>
> I'm Mason. I run Knotty Yoga, and with a few friends I've started Beyond the Freeze, a guide to gay Seattle and King County.
>
> Your recurring events page is the best list of its kind in this city, and we know how much work that is. Our site is by gay men, mostly for gay men, so we don't cover sapphic and QTPOC nights the way you do. We'd rather send people to you, by name: {link to the card}. Is the way we describe you right?
>
> Two questions, and no is a fine answer to both:
> 1. Where a night is on both our lists, may we check our dates against yours, with credit?
> 2. Would it help you to have anything of ours? We check our listings on a schedule, and you're welcome to all of it.
>
> We haven't copied anything from your page, and won't without a yes.
>
> With real thanks,
> Mason

## Queer Social Club

> Subject: Hello from Beyond the Freeze in Seattle
>
> Hi,
>
> I'm Mason, from Beyond the Freeze, a guide to gay Seattle and King County. I also run Knotty Yoga. I saw you're listing Seattle events now, and I'm glad.
>
> We do something a bit different: venues, groups, health services and moving here, along with the calendar. I'd rather we sent people to each other than did the same work twice.
>
> Would you be up for a short call? I'd like to hear what's working in Portland. I'd also like to ask whether you'd be happy for us to list your Seattle events from your calendar, with a link back to you.
>
> Mason

## Seattle Gay News and Seattle Gay Scene

> Subject: A calendar your readers could use
>
> Hi {name},
>
> I'm Mason. I run Knotty Yoga, and I've started Beyond the Freeze, a free, regularly checked guide to gay Seattle and King County: {link}
>
> You do the reporting, and we don't plan to. What we have is a calendar and a directory where every listing shows when it was last checked.
>
> If it would help {publication}, you're welcome to link to our calendar or subscribe to its feed. There's no charge and nothing to sign. When we mention news you broke, we'll link to your story.
>
> And if you'd ever write about why this city is so hard to make friends in, I'd love to talk.
>
> Mason

## EverOut and Out x Out

> Subject: May we use your queer event listings?
>
> Hi,
>
> I'm Mason, from Beyond the Freeze, a free guide to gay Seattle and King County. I also run Knotty Yoga.
>
> We'd like to check our calendar against yours, so we don't miss things. Before we do anything automatic, I want to ask: do your terms allow it, and if not, would you?
>
> We'd store the event's name, time and place, and link to your page as the source. We wouldn't copy your descriptions or pictures.
>
> If the answer is no, we'll keep reading it by eye like everyone else.
>
> Thanks,
> Mason

**TRACTION, Charlie's Queer Books, Pride Sports Seattle and GSBA** get the same question with "your calendar" for "your queer event listings".

## Evvnt

Evvnt has a publisher program; sign up through their site. Ask these before agreeing to anything:

> Hi,
>
> I run Beyond the Freeze, a free events and city guide for gay Seattle and King County. I'm looking at your publisher program and have four questions:
>
> 1. Can we get events for one metro area, or do we filter them ourselves?
> 2. Can we filter by category, and is there an LGBTQ one?
> 3. Your terms ask publishers not to change event content. May we show a shortened description, and add our own tags beside it?
> 4. Does it cost anything, and do you require ads or tracking on our pages? We don't allow either.
>
> Thanks,
> Mason

## Groups that help people who have just moved here

> Subject: A guide for people new to Seattle
>
> Hi {name},
>
> I'm Mason, from Beyond the Freeze, a free guide to gay Seattle and King County. I also run Knotty Yoga.
>
> We've written pages for people who've just moved: neighborhoods, what rent really costs, and which groups are easy to walk into alone. {link}
>
> If you talk with people who are new here, would you look it over and tell us what we got wrong or left out? If it's useful, share it as much as you like. There's no tracking on it, and nobody needs an account.
>
> We know gay men's Seattle best. For trans newcomers we point to the organizations that do that work, and I'd like to be sure we're pointing at the right ones.
>
> Thanks,
> Mason

# Reddit policy

The aim is to be useful there, so that people find the site and search engines and AI answers cite it. A post that reads as an ad does the opposite.

1. **Read the rules first, each time.** Every subreddit has its own rules on self-promotion, and they change. Check them on the day. If they say no links to your own site, don't post one. *(We haven't checked any subreddit's current rules yet.)*
2. **One account per person, under a name you'd own up to.** No spare accounts, no voting for each other, no asking friends to.
3. **Say it's yours, every time:** "I help run this one."
4. **Answer the question first, in the comment itself.** The link is extra. If the answer is only a link, don't post it.
5. **At least nine comments without a link for every one with.**
6. **Don't post first about the site** without asking the moderators.
7. **Never name someone, or say you saw them somewhere.** Never quote a Redditor on the site without asking.
8. **When someone says we're wrong,** thank them, fix it, and say it's fixed. Don't argue.
9. **If a moderator removes something,** leave it removed.
10. **Never write a comment with AI and post it as your own words.**

**A note to moderators:**

> Hi! I help run Beyond the Freeze, a free guide to gay Seattle and King County with no ads and no tracking. I'd like to share it once and ask people what we've missed. Is that OK here, and is there a day or a thread you'd prefer? If not, no problem, and thanks for the work you do.

**The post, if they say yes:**

> **Title:** We made a free guide to gay Seattle. What did we miss?
>
> A few of us got tired of guides that still list bars that closed years ago, so we made one where every listing shows when it was last checked. It has events, bars, groups you can join on your own, health services and pages for people who just moved here.
>
> It's free, with no ads and no tracking. Full disclosure: I run a yoga studio in town. It's listed under the same rules as everyone else, and nobody can pay to be on it.
>
> We're gay men writing about what we know, so for sapphic and trans scenes we point to people who do that better.
>
> {link}
>
> What's wrong, and what's missing?

**An answer to "how do I make friends here?":**

> What worked for people I know is anything that meets every week with the same people. One-off events are fun, but you start over each time. {Two or three real groups, with the day and place, and what a first visit is like.} Go three times before you decide.
>
> I help run a guide that lists more of these, if it's useful: {link}

# Contact tracker

Places and publications only. Never put a person's name, email address, phone number or anything they said about themselves here. Those stay in your own mail.

**Status** is one of: not sent · sent · followed up · yes · no · stopped.

| Who | Audience | What we asked | Sent by | Sent on | Status | Next step |
|---|---|---|---|---|---|---|
| Kremwerk complex | Venue we read | Telling them we read their list | | | not sent | |
| Cuff | Venue we read | Telling them we read their list | | | not sent | |
| Queer/Bar | Venue we read | Telling them we read their list | | | not sent | |
| Unicorn | Venue we read | Telling them we read their list | | | not sent | |
| Rendezvous | Venue we read | Telling them we read their list | | | not sent | |
| PNW Black Pride | Group we read | Telling them we read their list | | | not sent | |
| Three Dollar Bill | Group we read | Telling them we read their list | | | not sent | |
| Queer Mountaineers | Group | One calendar for all gym nights | | | not sent | |
| Seattle Quake | Group | Calendar address | | | not sent | |
| OutLoud Sports | League | LeagueApps key | | | not sent | |
| Queer City Sports | League | LeagueApps key | | | not sent | |
| ECSA | League | LeagueApps key | | | not sent | |
| Pride Sports Seattle | League | May we read the calendar | | | not sent | |
| TRACTION | Group | May we read the calendar | | | not sent | |
| Charlie's Queer Books | Shop | May we read the calendar | | | not sent | |
| GSBA | Chamber | Calendar export | | | not sent | |
| Sapphie Taffy | Curator | Credit, and checking dates | | | not sent | |
| Queer Social Club | Curator | A call, and listing their events | | | not sent | |
| Seattle Gay News | Press | Use our calendar | | | not sent | |
| Seattle Gay Scene | Press | Use our calendar | | | not sent | |
| EverOut | Publisher | Terms for reading listings | | | not sent | |
| Out x Out | Publisher | Terms for reading listings | | | not sent | |
| Evvnt | Network | The four questions | | | not sent | |

When someone says yes to our reading a calendar, record it in that source's `feed_permission_note` too. EV6 and EV5 go by that, not by this table. A no means the source is switched off the same day.

# Your steps

1. **Work through the go-live checklist** above.
2. **Read the messages and make them sound like you.** Each says you run Knotty Yoga; keep that in.
3. **Decide who sends what.** One person per place, so nobody hears from us twice.
4. **Before writing to the places whose events we read,** check that EV6 is importing them, so the link in the message shows their events.
5. **Run the soft launch,** then send in the order given.
6. **Turn on Offer listing kits** before the venue messages go out, since they link to a kit.
7. **Read each subreddit's rules** before anyone posts.
8. **Every quarter:** look at the tracker, and close anything that's gone quiet.

# Open Questions

None.

# Change Log

- **12/22/2026, later** — Regrouped into fewer, larger phases, as Mason asked: 1 became none here (old Phase 1 is now in RT4 1). The requirements didn't change. Entries below use the old phase numbers.
- **12/22/2026 (v0.1)** — First draft, from the outline's RT5 entry and milestone M3, the brainstorm's Phase F and incumbent table, EV6 §8.2's permission asks and EV5's aggregators. One code phase, the listing kit. No kit for services or health listings. The rest is the launch plan.
