# Celebrio

A learning project built with Next.js, React, Tailwind CSS and Supabase. Create a greeting card, preview the design and share a link that opens as an animated envelope.

![A fictional graduation card for Mira, signed by Ari](docs/graduation-card.png)

*Local preview of a fictional graduation card. No message was sent and no record was saved to a live database.*

## Try the editor

1. Open `/create` and choose **Farewell & Graduation**.
2. Enter a fictional recipient such as Mira and the heading **Your next chapter**.
3. Select a theme and seal. Check the preview before saving.
4. With a configured test database, save the card. Open the generated `/card/<slug>` link in another tab and click the envelope.

**Use fictional content for testing.** The current design treats card links as shareable. Anyone with access to a card link and the required database read permissions can see the saved content. Hiding the sender changes the display. The editor still submits the sender fields.

## Run locally

Use Node.js 22 or 24 and npm.

```bash
git clone https://github.com/OriginLab-dev/celebrio.git
cd celebrio
npm ci
```

Create `.env.local` in the repository root. Set both values using a dedicated Supabase test project.

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY
```

[The browser client](app/lib/supabase.js) uses both variables. Use only a publishable key here. Keep privileged keys out of the browser and repository.

```bash
npm run dev
```

Visit [the editor](http://localhost:3000/create). Restart the dev server after changing environment values. To check a production build, run `npm run build`, then `npm start`.

## Data model

[The editor](app/create/page.js) creates an eight-character identifier from a random UUID and inserts a row into `cards`. [The recipient page](app/card/%5Bslug%5D/page.js) looks up a single row by `slug`.

| Fields | Expected type |
| --- | --- |
| `slug` | Unique text |
| `occasion`, `recipient_name`, `salutation`, `relationship` | Text |
| `heading`, `message`, `closing`, `quote` | Text |
| `sender_name`, `sender_tag`, `theme`, `seal` | Text |
| `photo_data_url` | Text containing the image data URL, if supplied |
| `deco`, `sticky`, `hide_sender` | Boolean |

The repository has no database migration. A Supabase administrator must provision the table and review row-level security policies before using the save and read features. The client needs permission to insert and read cards. An unrestricted read policy can expose every card, even when the interface only requests one slug. Keep test data separate from personal content.

## Troubleshooting

- **The preview works but saving fails.** Check the project URL, publishable key, column names, unique slug constraint and insert policy.
- **A saved link displays “Data does not exist”.** Check the slug and read policy. The current interface uses the same message for a missing row and a failed query.

## License

This repository does not include a standalone license.
