# Owner's direction (latest first)
- 2026-11-28 (MAX PLAN, replaces the old weekly schedule in RULES.md and the TikTok plan): Amari wants the most posts Buffer can take without failing, on BOTH Instagram (6b07179f8541f09ecba0326b) and TikTok (6b0b810a8541f09ecbdd1cab). Buffer Free = 10 scheduled posts PER CHANNEL at once, so each run schedules 9 per channel (1 spare so nothing gets refused). 18 posts a week on each channel.
  Same slots on both channels (Jamaica time, dueAt with -05:00). Tue and Sat evening posts are at 5pm so they are already sent when the 6:17pm run starts:
  | Run | Days it fills | Slots per channel (9) |
  |---|---|---|
  | Saturday 6:17pm | Sun, Mon, Tue | Sun 8am, 12pm, 7pm / Mon 8am, 12pm, 7pm / Tue 8am, 12pm, 5pm |
  | Tuesday 6:17pm | Wed, Thu, Fri, Sat | Wed 8am, 7pm / Thu 8am, 7pm / Fri 8am, 12pm, 7pm / Sat 8am, 5pm |
  Content each run (until launch): Instagram = 6 pictures + 3 Reels (Reels in evening slots). TikTok = 6 Reels + 3 pictures (pictures in 8am slots). Instagram and TikTok share content: the 3 Instagram Reels also go on TikTok, plus 3 new TikTok Reels; TikTok's 3 pictures are copies of that run's Instagram pictures. So each run makes 6 new pictures + 6 new Reels. After launch, flip Instagram to 6 Reels + 3 pictures (use all 6 Reels on both).
  Keep the weekly mix balanced (patwah lessons, How yuh seh, Guess di word, game features, Tilly/skins, fun engagement) and never put two of the same kind back to back on one channel. Guess di word answers get revealed in the next post's caption on that channel.
  Files: pictures weeks/<first-date>.json -> posts/<first-date>/<id>.png (ids like 2026-12-02, 2026-12-02-noon, 2026-12-02-pm). Reels weeks/reel-<id>.json -> posts/reels/<id>.mp4. Render reels one at a time with a long timeout (each takes about a minute).
  TikTok captions: same rules (no em dashes, family friendly, "Coming soon to Google Play"), shorter, 3 to 6 hashtags, always #WahDiWord; set metadata tiktok.title. Log every post in log.json with "platform": "instagram" or "tiktok" and "slot".
  Always list each channel's scheduled posts first and skip filled slots. If a channel is refused for its limit, schedule what fits and finish the rest next run. If a channel is disconnected, send Amari what to tap to reconnect.
- 2026-11-25: AFTER LAUNCH: post more Reels than pictures (see the MAX PLAN above for how).
- 2026-11-25: Game not launched yet. Keep "Coming soon". Daily posts at 8am.
