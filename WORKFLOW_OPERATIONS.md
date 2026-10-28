# Production deployments

The Vercel project `jagadeeshan/nosavewa` is connected to `jagadeeshan/NoSaveWA`.
The connection and production `main` source were verified in Vercel on 2026-10-28.
Git pushes use that integration for normal deployments.

The GitHub Actions CLI-deploy workflow is now manual-only as a recovery option.
It no longer runs alongside the Git integration on each push. Run it only when
an explicit CLI deployment is needed; it still targets production and uses the
existing GitHub secrets. No credentials or Vercel project settings were changed.
