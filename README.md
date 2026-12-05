# agent_skills

A small collection of verification skills for AI agents, distilled from real tasks where a plausible-looking answer turned out to be wrong. Each skill is a single `SKILL.md` you can drop into an agent's skill directory.

## Skills

| Skill | What it prevents |
|---|---|
| [news_quote_recency_verification](news_quote_recency_verification/SKILL.md) | Treating a recycled quote as new confirmation — date the quote, match it to the event it describes, and hold the verdict when the dates do not line up. |
| [search_absence_verification](search_absence_verification/SKILL.md) | Calling a claim false just because a search found nothing — an empty search means *unverified*, not *debunked*. |
| [option_expiry_spread_verification](option_expiry_spread_verification/SKILL.md) | Ranking option spreads on misread expiry codes or single-leg costs — decode every expiry to a full date, check the combined spread, and treat a failed data fetch as *not evaluated*. |

## Usage

Copy the skill folder into your agent's skills directory (for example `~/.claude/skills/` or your agent framework's equivalent) and it will be picked up by its `name` / `description` frontmatter.

## License

MIT — see [LICENSE](LICENSE).
