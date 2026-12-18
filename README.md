# Pickle Ping venues

The venue list for Pickle Ping, an Android app that alerts you when a bar
that serves pickle martinis (pickletinis) is nearby.

The app downloads `venues.json` from the `main` branch of this repo:

```
https://raw.githubusercontent.com/martinb3/pickleapp-venues/main/venues.json
```

Changes to `main` reach the app the next time it refreshes its list, which
is at most once a day unless the user taps Refresh.

## Format

`venues.json` is a JSON array. Each entry is one venue:

```json
{
  "id": "pv-example-bar",
  "name": "Example Bar",
  "latitude": 20.6000,
  "longitude": -105.2300,
  "status": "WORTH_ASKING",
  "address": "Calle Ejemplo 123, Puerto Vallarta, Jalisco",
  "openingHours": "Daily 16:00-23:00",
  "phoneNumber": "+52-322-555-0100",
  "website": "https://example.com",
  "notes": "Martini list, and pickles on the burger.",
  "sourceUrl": "https://example.com/menu",
  "lastVerified": "2026-12-17"
}
```

| Field | Required | Notes |
|---|---|---|
| `id` | Yes | Unique, and never changed once published. The app uses it to remember alerts and confirmations. |
| `name` | Yes | |
| `latitude`, `longitude` | Yes | Decimal degrees for the venue's entrance. Never `0, 0`. |
| `status` | Yes | `CONFIRMED` or `WORTH_ASKING`. See below. |
| `address` | No | Street address, including the city. |
| `openingHours` | No | Free text. |
| `phoneNumber` | No | |
| `website` | No | |
| `notes` | No | Shown to the user. |
| `sourceUrl` | No | The page that supports the status. |
| `lastVerified` | No | `YYYY-MM-DD`, the date someone last checked the entry. |

## Statuses

- `CONFIRMED`: a pickletini is on the menu, or someone was served one there.
  These venues alert by default.
- `WORTH_ASKING`: the venue makes martinis and stocks pickles, but nobody has
  confirmed a pickletini. These only alert if the user turns that on.

## Rules for adding a venue

- Every entry needs a `sourceUrl` that a person has opened and read.
- Check the address and coordinates against a second source. Listings for
  the same venue sometimes disagree.
- Don't add a venue from memory or from an AI answer alone.
- The file must stay valid JSON. The app ignores a file it can't parse and
  keeps its last good copy.
