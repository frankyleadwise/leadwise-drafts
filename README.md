# LeadWise Drafts

Demo websites built for prospects during cold call sales motion.
Each subfolder = one prospect. Auto-deploys via Vercel to `*.leadwiseconnect.com`.

## How this works

1. Cold call a contractor with no website (or a bad one)
2. They say "show me"
3. I (Franky) prompt Claude with their GBP info
4. Claude generates HTML and pushes to `/[companyname]/index.html` here
5. Vercel auto-deploys
6. Site is live at `[companyname].leadwiseconnect.com` in ~30-60 seconds
7. I share the URL on the call, they see it, I close

Total time from "show me" to live URL: ~3 minutes.

## Folder structure

```
leadwise-drafts/
├── README.md          ← this file
├── vercel.json        ← subdomain routing config (do not modify)
├── _template/         ← reference site for Claude to follow
│   └── index.html
└── [companyname]/     ← one folder per prospect
    └── index.html
```

## Naming convention for prospect folders

- All lowercase
- Hyphens for spaces
- No special characters
- Match the subdomain you want

Examples:
- `joes-plumbing` → `joes-plumbing.leadwiseconnect.com`
- `tampa-bay-hvac` → `tampa-bay-hvac.leadwiseconnect.com`
- `acme-roofing` → `acme-roofing.leadwiseconnect.com`

## What happens after a prospect signs

1. Move the folder out of `leadwise-drafts` to its own repo (or keep it here, your call)
2. Swap `WEBHOOK_PLACEHOLDER` in the form action for their real GHL webhook URL
3. Point their custom domain at it (or transfer the GitHub repo to them)

## What happens to drafts that don't close

Leave them. Storage is free. Sometimes prospects come back in 30-60 days
when they see the site you built sitting at their subdomain.

If a folder gets old and you want to clean it up, just delete it from the repo.
The subdomain auto-stops working when the folder is gone.

---

Built with [Claude](https://claude.ai). Deployed on [Vercel](https://vercel.com).
