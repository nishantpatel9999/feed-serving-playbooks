---
name: feed-serving-playbooks
description: "Improve feeds using TikTok/Instagram/X ranking mechanics."
version: 1.0.0
author: Hermes (Nishant's agent)
license: MIT
category: social-media
metadata:
  hermes:
    tags: [feed, recommendation, ranking, tiktok, instagram, twitter, engagement, recommender-system]
    related_skills: [deep-research-apodex, social-media-content-calendar]
when_to_activate: |
  - user asks to build, improve, or tune a content feed / recommendation / suggestion system
  - user asks how TikTok, Instagram, or Twitter feeds work mechanically
  - user asks to replicate engagement mechanics of a platform feed
when_not_to_activate: |
  - simple social-media posting/scheduling tasks
  - scraping or data-collection tasks with no ranking component
  - one-off questions about a single post's reach
dependencies: []
portable: true
---

# Feed Serving Playbooks (TikTok, Instagram, Twitter/X)

## When to Use

Load this skill when the user asks to: build, improve, tune, or audit a content feed, recommendation engine, or suggestion system; understand mechanically how TikTok, Instagram, or Twitter/X ranks and serves content; or replicate documented platform engagement mechanics for a user-facing feed. Do NOT load for posting/scheduling, scraping, or single-post reach questions.

Distilled, evidence-labeled mechanics of how the three most engaging feeds rank and serve content, written so an AI agent can apply the same processes to improve feed suggestions for users. Every mechanism carries a provenance tier so the agent knows what is verified versus inferred:

- **[T1]** = original paper, open-source code, official engineering blog, or official disclosure page
- **[T2]** = peer-reviewed study or authoritative secondary source
- **[T3]** = press paraphrase of non-public documents (labeled, never silently trusted)
- **[INF]** = inference from documented mechanics, not a documented claim

## 0. Honest provenance note (read first)

No platform publishes its full production system. What is public: Twitter/X's complete serving code (2023, rewritten 2026), Meta's engineering blogs and AI system cards, TikTok's regulatory disclosures and one confirmed internal document (via press), plus ByteDance's infrastructure papers. Numeric weights are rare: Twitter/X published them twice (2023, 2026); Instagram publishes formula shapes only; TikTok publishes only the structural equation. Treat every number below as a dated snapshot, not a live constant.

## 1. The universal architecture (verified in all three platforms)

Every engaging feed runs a three-stage pipeline:

1. **Candidate generation (recall):** pull 500-1,500 items from a pool of millions, from multiple independent sources. Two source families:
   - **Follow graph (in-network):** content from accounts the user follows or engages with. Twitter: Earlybird search index + Real Graph user-pair model [T1]. Instagram Feed/Stories rank follow-graph content with relationship-closeness predictions [T1].
   - **Interest graph (out-of-network):** content from accounts the user does not follow, found via co-engagement collaboration ("users like you also watched..."), embeddings, and graph traversal. TikTok co-engagement retrieval [T1]; Twitter UTEG on GraphJet (~15% of timeline) + SimClusters (145k communities) + TwHIN embeddings [T1]; Instagram Explore two-tower retrieval + IGQL seed-account expansion [T1].
2. **Multi-task ranking:** one shared neural model predicts a SEPARATE probability per engagement action — positives (like, comment, share, save, follow, watch-through, dwell) AND negatives (not-interested, see-less, hide, skip, report, early-exit). Twitter Heavy Ranker: 10 labels, ~48M params [T1]. Instagram: MTML heads per surface, 1,000+ models in production [T1]. TikTok: predicted probabilities of like, share, comment, skip [T1 disclosure].
3. **Value model + serving heuristics:** combine predicted probabilities into one score with a weighted sum; negative actions carry negative weights. Then apply hard rules: diversity, fatigue, recency, integrity filters, dedup.

## 2. The engagement formulas (verbatim where published)

**TikTok (internal document confirmed authentic, via NYT 2021) [T3]:**
```
score = Plike*Vlike + Pcomment*Vcomment + Eplaytime*Vplaytime + Pplay*Vplay
```
Optimization targets: retention (users return), time spent, daily active user growth. Penalty terms include `same_tag_today` (repeat tags within a day) and `same_author_seen`.

**Twitter Heavy Ranker (April 5, 2023, verbatim from the open repo) [T1]:**
```
favorite 0.5 | retweet 1.0 | reply 13.5 | good_profile_click 12.0
video_playback50 0.005 | reply_engaged_by_author 75.0
good_click 11.0 | good_click_v2 (2-min dwell) 10.0
negative_feedback_v2 -74.0 | report -369.0
```
A reply is worth 27x a favorite; one predicted report cancels ~738 favorites. The 2026 xAI rewrite publishes: reply 5.0, retweet 1.0, share 2.118, dwell 0.05, quote 5.0, report -234.0 [T1].

**Instagram Explore (official engineering blog) [T1]:**
```
ExpectedValue = W_click*P(click) + W_like*P(like) - W_see_less*P(see less) + ...
```
Weights are per-surface, tuned by Bayesian optimization; values are not published. Feed's five watched predictions: dwell a few seconds, comment, like, share, tap profile [T1]. Reels adds: reshare, watch-through (percentile vs same-length videos), audio-page visit, dismiss-in-under-3-seconds [T1].

## 3. The addictive-loop mechanisms (documented, with citations)

These are the levers that make the feeds feel irresistible. Build them deliberately and tune them consciously:

1. **Watch-time dominance.** Watch time/completion carries the largest weight on TikTok (WSJ 100-bot study [T3]; official newsroom: finishing a long video is the strongest interest signal [T1]). Rewatch and replay are separately weighted [T1/T3]. Dwell gets its own prediction on every Instagram surface [T1] and Twitter's `good_click_v2` literally scores a 2-minute conversation stay [T1].
2. **Variable-ratio reward schedule.** An infinite swipe feed with unpredictable per-item reward is the operant-conditioning schedule most resistant to extinction. Peer-reviewed analysis frames infinite scroll + personalized unpredictable reward as a dopamine-loop design with no stopping cues [T2]. The platforms do not use this framing publicly, but the mechanics (randomized exploration slots + high-variance ranking) are documented [INF from T1].
3. **Session-level optimization, not post-level.** Instagram predicts "how likely the first post keeps you in the session" and "how likely the user keeps scrolling after the top post" [T1]. This shifts the objective from maximizing one click to maximizing session continuation.
4. **Real-time feedback loops.** Monolith (ByteDance) trains online: user actions flow back into the model at minute granularity, measured at +14-18% AUC over batch training [T1]. Instagram Explore fine-tunes hourly [T1]. This is what makes the feed feel like it "knows you": today's behavior changes tonight's model.
5. **Cold-start onboarding capture.** New TikTok users pick interest categories; first likes/comments/replays trigger an immediate early recommendation round [T1]. Instagram seeds new users from popular media + follow-graph fallback [T1]. New CONTENT gets staged exposure: Trial Reels shows new content to a small non-follower pool before widening [T1]; TikTok distributes new uploads to similar-interest peers first [T1].
6. **Exploration budget.** Measured feeds are only 30-50% exploitation of known interests (WWW 2024 audit [T2]) — the rest is deliberate exploration. TikTok officially injects out-of-interest videos [T1]. Instagram blends exploit sources (embedding similarity to your history) with explore sources (trending, popular) with tunable weights [T1]. Twitter's 2026 stack adds DPP reranking for diversity [T1].
7. **Similarity pacing.** TikTok replaces consecutive too-similar videos (same sound) [T1]; Twitter decays each consecutive tweet from the same author by 0.5x down to a 0.25 floor [T1]. Boredom fixes in the TikTok document: dispersion + forced recommendation [T3].
8. **Negative feedback as a first-class signal.** All three platforms predict rejection probabilities (not-interested, see-less, hide, skip, report, block, mute) and subtract them. Twitter: report -369 [T1]. Instagram: `(1 - P(not interested))^weight` multiplies the score down [T1]. This is half the loop: what you skip teaches as much as what you watch.
9. **Social proof gating.** Twitter excludes out-of-network tweets with no second-degree connection [T1]. Recommended content that a friend also engaged with ranks higher — the recommendation borrows trust.
10. **Integrity suppression layered last.** Visibility filters (drop / interstitial / downrank) run as a separate rule engine after ranking [T1]. Like-bait detection and suppression is documented at TikTok [T3].

## 4. Agent implementation checklist (apply to any feed system)

When building or improving a feed recommender, implement in this order:

1. **Instrument the signal set first.** Log per impression: watch time, completion %, rewatch, like, comment, share, save, follow, profile visit, skip depth, not-interested, hide, report. Without negative signals the system only learns what people click, not what they regret.
2. **Build multi-task ranking, not one engagement score.** One model, separate probability heads per action. Combine with an explicit value-model formula where weights are config, not hardcoded (Twitter's lesson: weights changed quarterly and live behind config).
3. **Weight rejections as heavily as rewards.** Use the published ratios as a starting point (reply/like ~13-27x; report/negative-feedback strongly negative). Re-tune per your product goal.
4. **Run two candidate sources with a target mix.** ~50% follow-graph (fast, safe) and ~50% interest-graph (discovery, growth), blended per user. Start interest-graph sourcing with co-engagement collaboration; upgrade to embeddings when you have interaction volume.
5. **Add an exploration budget of 30-50%.** Blend trending/popular sources with similarity sources; keep the mix tunable, not fixed.
6. **Enforce diversity and pacing rules at serving time.** Author decay (0.5x consecutive, floor 0.25), same-topic/same-sound suppression, duplicate filters, recency windows (48h for fast feeds), and forced out-of-interest injections.
7. **Close the loop in near-real-time.** Fine-tune the ranker at least hourly; minute-level if infrastructure allows. The addictive feel comes mostly from feedback latency.
8. **Stage cold content.** New items get a small test pool; winners expand. New users get category onboarding + popular-feed fallback.
9. **Evaluate on sessions, not clicks.** Track return rate, session length, and long-term satisfaction surveys (Meta's "worth your time" pattern [T1]) alongside engagement.
10. **Implement wellbeing guardrails as product features, not afterthoughts.** Session breaks, break-out-of-rabbit-hole diversification, and easy negative-feedback controls are documented platform responses to regulatory pressure (EU DSA proceedings against TikTok opened Feb 2024 over addictive design and rabbit-hole risk [T2]). An agent improving feeds should treat guardrail knobs (dispersion, forced diversity, session-level satisfaction) as first-class ranking objectives, because engagement-maximization without them now carries regulatory and brand risk.

## 5. Failure modes to avoid

- **Click-bait weighting collapse:** weighting active interactions (comments/replies) far above passive ones drove the 2018 Facebook MSI controversy — sensational content wins. Balance active-weight bonuses with quality signals.
- **Exploration collapse:** if the exploration share drifts to ~0, the feed becomes repetitive and retention decays after weeks. Monitor interest-cluster entropy over days, not hours.
- **Negative-signal blindness:** a feed that never suppresses on "not interested" trains users to stop giving feedback, which degrades every model downstream.
- **Weight blindness:** predicted probabilities are not engagement counts. Twitter's own README warns a report weight 468x a like does NOT mean one report cancels 468 likes — the weights scale probability estimates. Always calibrate heads before tuning weights.
- **Stale snapshots:** all published weights are dated (2023, 2026). Re-verify against the live repos before copying numbers.

## 6. References

- Twitter 2023 repo: github.com/twitter/the-algorithm (+ the-algorithm-ml; Heavy Ranker weights: the-algorithm-ml/projects/home/recap/README.md) [T1]
- Twitter engineering blog, 31 Mar 2023: blog.x.com/engineering/en_us/topics/open-source/2023/twitter-recommendation-algorithm [T1]
- X 2026 Rust rewrite: github.com/xai-org/x-algorithm (param.rs weights, 48h age filter, DPP theta 0.65) [T1]
- ByteDance Monolith: arxiv.org/abs/2209.07663 (online training, collisionless embeddings, +14-18% AUC) [T1]
- TikTok official disclosures: newsroom.tiktok.com/how-tiktok-recommends-videos-for-you; tiktok.com/safety/.../recommendation-system [T1]
- TikTok internal doc (confirmed authentic, via NYT 5 Dec 2021): nytimes.com/2021/12/05/business/media/tiktok-algorithm.html [T3]
- WSJ TikTok bot study, Jul 2021: wsj.com/articles/tiktok-algorithm-video-investigation-11626877477 [T3]
- Meta: engineering.fb.com/2023/08/09/ml-applications/scaling-instagram-explore-recommendations-system (Explore funnel, PSelect distillation) [T1]
- Meta: engineering.fb.com/2025/05/21/production-engineering/journey-to-1000-models-scaling-instagrams-recommendation-system (MTML, ESR/LSR) [T1]
- Meta: engineering.fb.com/2020/12/10/web/how-instagram-suggests-new-content (constrained exploration, negative factors) [T1]
- Instagram ranking explainers: about.instagram.com/blog/announcements/instagram-ranking-explainer (Mosseri 2023); transparency.meta.com/features/explaining-ranking/ig-feed, ig-stories [T1]
- Meta News Feed survey-value design: tech.facebook.com/engineering/2021/1/news-feed-ranking/ [T1]
- Feed-composition audits: Vombatkere et al., WWW 2024, doi 10.1145/3589334.3645600; arXiv 2503.20030; arXiv 2504.18140 [T2]
- Variable-reinforcement analysis: PMC13714269, PMC11804976 [T2]
- EU DSA proceedings vs TikTok, Feb 2024: European Commission press corner [T2]

## 7. Verification status

Built 2026-12-06 from three parallel evidence-gathering runs. Twitter claims spot-checked verbatim against raw.githubusercontent.com. TikTok CoPE premise from the research brief was rejected during research (no ByteDance CoPE publication exists) and is excluded. Known gaps: TikTok numeric weights (unpublished), Instagram value-model weight values (unpublished), Monolith deployment scope inside TikTok main feed (unstated), third-party audit reproducibility caveats. See section 0 provenance tiers.