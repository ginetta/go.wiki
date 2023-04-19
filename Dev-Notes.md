# History

- setup by @sam "This was very explicitly and clearly a POC with was put on hold after 3 days investment." "Btw, what Simon wanted was very different from what go was offering, which is why this is a fork and not some PRs"


# Stack

- Web: Vercel
- Redis: Upstash
- DB: Planetscale
- Media: Cloudinary


# Know Issues

- The DB goes to ["sleep"](https://planetscale.com/docs/concepts/database-sleeping#when-do-we-sleep-databases) and users can't login or create an account. Need to wake up by login to the provider.