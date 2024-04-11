# History

This service was setup by @samspycher but after a year it had only been used for 4 redirect links (see [Slack post](https://ginetta.slack.com/archives/C08PW4M4L/p1711529621356639) by @mountainash)

> :question: Can we take down the POC https://go.ginetta.net/ ? It’s been online since Oct 2022 and only been used to create 4 links:
> * `/cto-assignment` -> https://drive.google.com/file/d/16L21mn-k0Ifqx115KwBoOoWL5mv5M33c/view
> * `/opensession` -> https://calendar.google.com/calendar/u/0/appointments/schedules/AcZssZ3ucJKrvmPvVhTRJXfec78aEOvOF5X9hKgQE-MNyeIOJ_F0BxY8ZAyH7MHGMHo1dK_bBo0yJBu6
> * `/roundtable` -> https://digital.ginetta.net/de-ch/digital-roundtable-july
> * `/workspace` -> https://workspace.ginetta.net/
> 
> Nearly all of these links are outdated (if any are still needed I could setup a simple redirect on Cloudflare?). @simon is it OK to clean-up :wastebasket: - this and it’s related services (Github Fork/PlanetScale DB/Upstash DB/Vercel FE)

## 2024-04-11

@mountainash deleted the Planetscale DB, UpStash DB and Vercel project, and added this log to the Wiki https://meet.ginetta.net/simon was setup as a short URL to Simon's new booking URL directly on Cloudflare.

**Replacement Suggestion:** https://github.com/yusukebe/url-shortener

# Stack

- Web: Vercel
- Redis: Upstash
- DB: PlanetScale
- Media: Cloudinary
- Email: AWS 

# Know Issues

- The DB goes to ["sleep"](https://planetscale.com/docs/concepts/database-sleeping#when-do-we-sleep-databases) and users can't login or create an account. Need to wake up by login to the provider.