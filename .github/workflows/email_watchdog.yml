#!/usr/bin/env python3
"""
email_watchdog.py — Itty Bitty Gaming News
Runs after the daily send window (which closes 11:30pm PT). If Mailchimp shows NO
campaign sent that day (Pacific time), it fails loudly (red run = GitHub emails you) and, if a Discord
webhook is configured, posts an alert there too.
"""

import os
import sys
from datetime import datetime, timedelta, timezone
from zoneinfo import ZoneInfo

import requests


def env(name: str, default: str = "") -> str:
    return os.getenv(name, default).strip()


API_KEY   = env("MAILCHIMP_API_KEY")
WEBHOOK   = env("DISCORD_WEBHOOK_URL")
FORCE     = env("WATCHDOG_FORCE", "").lower() in ("1", "true", "yes")
PT        = ZoneInfo("America/Los_Angeles")


def main() -> None:
    if not API_KEY or "-" not in API_KEY:
        print("::error::MAILCHIMP_API_KEY is missing or malformed.")
        sys.exit(1)

    now_pt = datetime.now(PT)
    # The send window now closes at 11:30pm Pacific, so the check runs just after it.
    # It acts at 11pm-1:59am Pacific. Between midnight and 2am it checks YESTERDAY,
    # so a delayed GitHub trigger still checks the right day.
    if not FORCE and now_pt.hour not in (23, 0, 1):
        print(f"[WATCHDOG] {now_pt:%H:%M} PT is outside the check window — nothing to do.")
        return

    check_day = now_pt if now_pt.hour == 23 or FORCE else now_pt - timedelta(days=1)
    day_start_pt  = check_day.replace(hour=0, minute=0, second=0, microsecond=0)
    day_end_pt    = day_start_pt + timedelta(days=1)
    since_utc     = day_start_pt.astimezone(timezone.utc).strftime("%Y-%m-%dT%H:%M:%S+00:00")
    before_utc    = day_end_pt.astimezone(timezone.utc).strftime("%Y-%m-%dT%H:%M:%S+00:00")
    dc            = API_KEY.split("-")[-1]
    url           = f"https://{dc}.api.mailchimp.com/3.0/campaigns"

    r = requests.get(
        url,
        headers={"Authorization": f"Bearer {API_KEY}"},
        params={
            "status": "sent",
            "since_send_time": since_utc,
            "before_send_time": before_utc,
            "count": 50,
            "fields": "campaigns.id,campaigns.send_time,campaigns.settings.subject_line,campaigns.emails_sent",
        },
        timeout=30,
    )
    if not r.ok:
        print(f"::error::Mailchimp API check failed: HTTP {r.status_code} {r.text[:300]}")
        sys.exit(1)

    campaigns = r.json().get("campaigns", [])
    print(f"[WATCHDOG] Campaigns sent on {day_start_pt:%Y-%m-%d} (PT): {len(campaigns)}")
    for c in campaigns:
        print(f"  - {c.get('send_time')}  {c.get('settings', {}).get('subject_line')}  (sent to {c.get('emails_sent')})")

    if len(campaigns) >= 1:
        print("[WATCHDOG] ✅ Email went out today.")
        if len(campaigns) > 1:
            print(f"::warning::{len(campaigns)} campaigns were sent today — possible duplicate sends.")
        return

    msg = (f"⚠️ **IBGN watchdog:** no newsletter email was sent on {day_start_pt:%B %-d}. "
           "Check the 'Itty Bitty Gaming News - Digest' run in GitHub Actions.")
    print(f"::error::{msg}")
    if WEBHOOK:
        try:
            requests.post(WEBHOOK, json={"content": msg}, timeout=15)
        except Exception as ex:
            print(f"[WATCHDOG] Discord alert failed: {ex}")
    sys.exit(1)


if __name__ == "__main__":
    main()
