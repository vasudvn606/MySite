# Vasudevan Sriram Portfolio

A single-page portfolio for Vasudevan Sriram focused on AI, automation, UiPath, enterprise transformation, and GitHub project work.

## Files

- `Vasudevan_Sriram_Portfolio_Single.html` - Main portfolio page.
- `Vasudevan_Sriram_Portrait.jpg` - Portrait used in the assistant section.
- `Vasudevan_Sriram_Resume.pdf` - Downloadable resume linked from the page.

Keep these files in the same folder so the portrait and resume links continue to work.

## Features

- Responsive one-page portfolio layout.
- LinkedIn, WhatsApp, GitHub, and email icon links.
- Resume download link.
- Signature Work section populated from the public GitHub account `vasudvn606`.
- Excludes `MySite` and `Python-learn` from the project list.
- Portfolio assistant that answers questions using profile, experience, contact, and project data.
- Reduced-motion support for users who prefer less animation.

## Open Locally

You can open the HTML file directly in a browser:

```text
Vasudevan_Sriram_Portfolio_Single.html
```

For the live GitHub project fetch, serving the folder over localhost is more reliable than opening with `file://`.

```powershell
python -m http.server 8017
```

Then open:

```text
http://127.0.0.1:8017/Vasudevan_Sriram_Portfolio_Single.html
```

## Update Content

Most portfolio text and links are stored in the `profile` object inside the HTML file. Update that object to change:

- Name, role, email, phone, social links.
- About and experience copy.
- Assistant suggestions and responses.
- GitHub username and excluded repositories.

## Notes

The page includes fallback project data so the Signature Work section still renders if GitHub is unavailable.
