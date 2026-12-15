# WatchPick

Personal movie and series finder for Netflix, Prime Video, Disney+ and HBO in Singapore.

- Lists, posters, ratings, runtime and trailers from TMDB
- Netflix Top 10 for Global, Korea, Singapore and US, refreshed every Wednesday by GitHub Actions (`scripts/update_top10.py`)
- English by default, Korean with the button at the top right

API keys live on the server (Supabase Edge Function `watchpick-api`, secrets `TMDB_KEY` and `OMDB_KEY`), so the site never asks for them. The weekly job reads the TMDB key from the `TMDB_KEY` repository secret.

This product uses the TMDB API but is not endorsed or certified by TMDB.
