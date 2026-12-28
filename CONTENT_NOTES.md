# Content notes

## 2026-12-28 content handover

- Opening the breaking-news award popup by clicking — the "Practitioner of the Year" honors card or the fixed "Breaking" pill — now starts the ceremony video with sound, because the click is a user gesture. The once-per-visit timed auto-open has no gesture, so it still opens paused with the controls ready. Closing the popup pauses playback.
- The Upcoming Events left column now shows the event's start month alongside the year (NOV 2026, FEB/MAR/JUN 2027). It is a static label per row (matching how the year is authored); multi-day events keep the full date range in the detail line.
- The Media section's featured recording is now the Virus Bulletin 2026 (Seville) talk "Break the Silence: Tracking Silent Lynx Through Exposed Infrastructure" (with Julian-Ferdinand Vögele), on the Virus Bulletin YouTube channel — the recording of the Silent Lynx research that headlines the Research section. The large featured poster is a self-hosted wide frame from the talk's opening showing both presenters on the VB2026 stage (1600×900, assets/media/vb-2026-silent-lynx-video.jpg) — deliberately not the YouTube auto-thumbnail, which was a content slide. The featured-card title font was reduced and set to wrap within its column (overflow-wrap) so a long title no longer spills out. The Black Hat USA 2025 "Hacking the Status Quo" panel it replaced now leads the video-archive grid (reusing its existing poster image).

## 2026-12-26 content handover

- Black Hat Europe (Dec 9–10, 2026) has passed, so its "Eyes on the Edge" briefing moved from Upcoming Events into the Speaking archive, following the usual move-on-completion pattern.
- DistrictCon Year Two ("DisCO TOgether") is Feb 6–7, 2027 at the Capital Hilton, Washington, D.C. (per districtcon.org). Added as an attending appearance in Upcoming Events and the signal bar; linked to districtcon.org until a dedicated 2027 page exists.
- DEVCORE CONFERENCE 2027 is a single day, Sat Mar 13, 2027, at the Taipei International Convention Center (TICC), Taipei (per conf.devco.re/2027). The "Eyes on the Edge: From an In-the-Wild AitM Framework to an IP-Camera Vulnerability Chain" briefing — the same research given at Black Hat Europe 2026 — appears on the 2027 agenda; added as a speaking appearance in Upcoming Events and the signal bar, linked to the agenda. No per-talk time is published yet, so the row shows the date only. Reuses the existing DEVCORE event logo.

## 2026-12-23 content handover

- The Honors band's second card and the breaking-news popup cover the 2026 SANS Difference Makers Award: Practitioner of the Year in the DFIR & Threat Intelligence Forensicator category, announced at the December 15, 2026 ceremony in Washington, D.C. Category wording follows the awards page (https://www.sans.org/go/difference-makers-awards-2026).
- The popup video is footage from the ceremony (kept as recorded — horizontal 720p, ~101 s, H.264, ~9 MB; losslessly remuxed for fast-start streaming). It uses `preload="none"`, so the file only downloads when a visitor presses play. The video poster is the opening wide stage frame; the Honors trophy still is a close-up from the acceptance remarks shown during the ceremony.
- The popup auto-opens once per visitor (remembered in `localStorage`) and is reopenable from the fixed "Breaking" pill; the Honors card opens it too, and falls back to the awards page when scripting is unavailable.

## 2026-12-06 content handover

- The Reuters news card uses the lead photo of the Orsk oil refinery from the story’s syndicated copy, credited to Reuters/Stringer and taken on Aug 28, 2025. The local WebP retains the Reuters watermark. [CNA’s syndicated copy](https://www.channelnewsasia.com/business/kazakhstan-linked-hackers-targeted-russian-refinery-spied-city-government-researchers-say-6459426).

## 2026-12-05 content handover

- Added Reuters's Oct 14, 2026 coverage of the Silent Lynx research by Chi-en Shen and Julian-Ferdinand Vögele, reported by Raphael Satter.

## 2026-11-25 content handover

- The UZH event logo (`assets/logos/uzh-white.svg`) is the unmodified white UZH logo served by the event host, cybersecurity.dsi.uzh.ch.
- The Beers with Talos guest episode (Nov 12, 2026) uses the title, date and running time (1:14:24) from the show's Buzzsprout feed; the cover is the official show artwork resized to 600 × 600.
- The Cisco Agentic AI Roadshow talk (Nov 12) has passed and auto-hides from Upcoming Events. It is intentionally not added to the Speaking archive.
- Honors band: the LABScon image is photo 1 of the Sep 21, 2026 X post (x.com/ashl3y_shen/status/2102020024676622690), cropped square around the trophy and medal; the card links to that post.

## 2026-10-29 content handover

- Added the supplied CERT-EU conference speaking photo to the public photo gallery. The card uses a general 2026 caption because no talk title was provided.

Content was researched from public sources through 2026-10-22 and separated by evidence type:

- **19 authored publications:** 14 Cisco Talos posts, one Google TAG post, two Mandiant/FireEye posts and two IEEE papers.
- **Public speaking:** two upcoming 2026 appearances, two completed October 2026 appearances, and a verified archive extending to HITCON/CODE BLUE in 2015.
- **Recordings:** five verified YouTube videos and one direct TROOPERS recording.
- **Media:** podcast appearances, a 12-episode Mandarin podcast project linked to Ashley by Malspace, profiles, research interviews, recent X posts and news coverage.
- **Community:** HITCON GIRLS co-founder and Rhacklette organizer.
- **Program roles:** Black Hat USA/Asia, HITCON, HITB, BlueHatIL and State of Statecraft review boards; BlueHat Shanghai 2019 Content Advisory Board.

Every publication, event, recording and role in the mockup links to its public source.

## 2026-10-27 content handover

- Moved the completed CERT-EU Annual Conference and Virus Bulletin appearances from Upcoming Events into the Speaking archive; State of Statecraft remains represented only as a review-board role.
- Added Cisco’s Securing the Agentic Era roadshow in Zurich (Nov 12) as an upcoming speaking appearance; Black Hat Europe (Dec 9–10) remains upcoming.
- Added Black Hat Asia 2027 (Feb 28–Mar 3, Singapore) as an upcoming attending event, separate from speaking appearances.
- Added the Oct 14 Cisco Talos/Recorded Future UAT-6275 research as the latest feature and retained the Sep 30 Antino research in the archive.

The current portrait is the 400×400 image served by Ashley's public X profile and is marked as temporary. The community cards use the unmodified official HITCON GIRLS and Rhacklette logos from their respective sites.

## LinkedIn caveat

The publicly indexed LinkedIn profile exposes the current employer, Zürich location, network counts and limited recommendation snippets, but not a complete About section, education history or full employment dates. The mockup does not invent missing fields. A LinkedIn export or Ashley's direct review is needed before claiming the production site contains *all* LinkedIn data.

## Publication caveat

Conference decks and vulnerability credits are intentionally not counted as authored publications. CVE-2026-32683 and CVE-2022-2856 appear in a separate discovery strip. Education and degree claims are omitted until Ashley confirms them.

Firstory, Apple Podcasts and the show's RSS metadata do not name Ashley directly. Malspace's July 2025 interview notes explicitly label *The Hacks Between Us* as Ashley's podcast, so the mockup uses qualified wording until Ashley confirms the host/creator credit.
