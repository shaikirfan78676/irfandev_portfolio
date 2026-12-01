# Irfan's Developer Portfolio

A React 18 and Vite portfolio application using React Router, Redux Toolkit and Tailwind CSS. The repository includes portfolio pages for the developer introduction, skills, projects/blog content, resume assets and contact information.

## Run locally

Requirements: Node.js and npm.

```bash
npm install
npm run start
```

Create a local `.env` file only if the application requires environment configuration. Start from `.env.example`. Do not commit `.env` files or private credentials. Values prefixed with `VITE_` are bundled into client-side code and are visible to visitors; never place private API keys, database passwords, or service-role keys in them.

## Production build

```bash
npm run build
npm run serve
```

## Stack

- React 18 and Vite
- React Router
- Redux Toolkit
- Tailwind CSS
- Recharts and D3.js dependencies

## Security note

If a credential was ever committed to this repository, deleting the file does not invalidate the credential or remove it from Git history. Revoke and rotate any real exposed credentials with their respective providers, then review repository history and access logs.

## Acknowledgement

The initial project scaffold includes tooling and structure generated with Rocket.new.
