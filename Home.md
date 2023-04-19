# Stack

- Web: Vercel
- Redis: Upstash
- DB: PlanetScale
- Media: Cloudinary

# Know Issues

- The DB goes to ["sleep"](https://planetscale.com/docs/concepts/database-sleeping#when-do-we-sleep-databases) and users can't login or create an account. Need to wake up by login to the provider.