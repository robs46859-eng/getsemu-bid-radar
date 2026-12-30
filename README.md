# SEMU Parking Structure Bid Radar

[View the signup page](https://getsemu.com/)

Engineering firms can request a four-week trial of a weekly parking structure bid brief and specify their region and interest in design, restoration or both. The software handles opt-in and preferences. Research and email delivery are manual.

## How I handle repeat signups

The [form](index.html) posts to a [Node.js HTTP server](server.mjs). The server limits the request body to 8 KiB and checks the form encoding, fields and consent. It normalizes the email address and uses its SHA-256 digest as a filename.

The server writes a private temporary file, then creates a hard link at the final path. If a record already exists, the original preferences stay intact. Both submissions receive the same acknowledgment. The JSON contains the actual address, so the storage directory must stay private.

## Run locally

Use Node.js 20 or later. No third-party runtime packages are required.

```sh
export SIGNUP_DIR="$(mktemp -d)"
PORT=3000 npm start
```

Open [the form](http://localhost:3000/bid-radar/). From another terminal, try the following request twice against the local server.

```sh
curl -i http://localhost:3000/bid-radar/signup \
  --data 'email=reader@example.invalid&firm=Demo&scope=both&consent=yes'
```

## Verification and limits

Seven local HTTP checks at `a8c3ac7` covered two page routes, missing consent (400), unsupported encoding (415), oversized input (413), a valid request (200) and a repeat with different email casing (200). The two successful requests left one record with the original preferences. These were local smoke checks. The repository has no automated test suite.

For deployment, point `SIGNUP_DIR` at persistent storage outside the web root that supports hard links. The default is `~/.getsemu-bid-radar-signups`. Keep the same directory across releases. Set `PORT` if the host does not supply it. The app has no automated mailing, preference update or procurement feed.
