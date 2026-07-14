# Next.js App Router — Multi-Page Demo

A small Next.js project built to practice the **App Router**: folder-based
routing, root layouts, nested layouts, and dynamic routes.

## Getting started

```bash
npm install
npm run dev
```

Open http://localhost:3000 in your browser.

To verify a production build:

```bash
npm run build
npm run start
```

## Folder structure

```
app/
├── layout.js                          # Root layout — Header + Footer on every page
├── page.js                            # /
├── globals.css                        # Shared styles
├── about/
│   └── page.js                        # /about
├── contact/
│   └── page.js                        # /contact
├── services/
│   ├── layout.js                      # Nested layout — only wraps /services/*
│   ├── page.js                        # /services
│   ├── web-development/
│   │   └── page.js                    # /services/web-development
│   ├── mobile-development/
│   │   └── page.js                    # /services/mobile-development
│   └── ui-ux/
│       └── page.js                    # /services/ui-ux
├── blog/
│   ├── page.js                        # /blog
│   └── [slug]/
│       └── page.js                    # /blog/:slug  (dynamic route)
└── students/
    ├── page.js                        # /students
    └── [id]/
        └── page.js                    # /students/:id  (dynamic route)
```

## What each concept demonstrates

| Concept | Where | What it shows |
|---|---|---|
| Root layout | `app/layout.js` | Header/Footer wrap **every** route in the app |
| Nested layout | `app/services/layout.js` | An extra sidebar + badge that appears **only** on `/services` and its children — not on `/`, `/about`, `/blog`, etc. |
| Static routes | `about/`, `contact/` | Plain folder → URL mapping |
| Dynamic route | `blog/[slug]/page.js` | `/blog/react` renders "Blog: react" by reading `params.slug` |
| Dynamic route | `students/[id]/page.js` | `/students/25` renders "Student ID: 25" by reading `params.id` |

## Routes to test manually

- `/`
- `/about`
- `/contact`
- `/services`
- `/services/web-development`
- `/services/mobile-development`
- `/services/ui-ux`
- `/blog`
- `/blog/react` (or any slug, e.g. `/blog/hello-world`)
- `/students`
- `/students/25` (or any id, e.g. `/students/7`)

This project was verified with `npm run build` (all 12 routes compile) and
by curling every route in a running server to confirm the Header/Footer,
the Services nested layout, and both dynamic params render correctly.
