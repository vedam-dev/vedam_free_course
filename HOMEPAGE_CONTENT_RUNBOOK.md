# Homepage Content Runbook

This runbook documents how the public CodeSprint homepage is assembled and how
course content reaches the landing page and video watch page.

## Codepaths

| Area | Source | Purpose |
| --- | --- | --- |
| Homepage route | `src/app/home/page.tsx` | Server route that renders the client homepage. |
| Page composition | `src/app/home/client/HomePage.tsx` | Orders the homepage sections: hero, sponsor/video info, courses, certificates, outcomes, about, and FAQ. |
| Hero/header | `src/app/home/client/components/Landing.tsx` | Shows the CodeSprint hero, login/signup buttons, logout/avatar state, quote rotation, Telegram community CTA, and instructor artwork. |
| Sponsor/video info | `src/app/home/client/components/VideoInfo.tsx` | Shows Vedam/CodeSprint branding, university logos, and a thumbnail that switches to a YouTube embed on play. |
| Course section | `src/app/home/client/components/VideoCourses.tsx` | Fetches course content from `/api/content`, renders outcome banners and Year 1 build videos, and routes logged-in learners into `/videos`. |
| Watch page | `src/app/videos/VideoWatchPageContent.tsx` | Finds the selected video by `shortcode`, renders the player and topic accordion, records completion, and triggers certificates when a topic is complete. |
| Player | `src/app/videos/VideoPlayerCard.tsx` | Embeds either Streamable or Google Drive based on `NEXT_PUBLIC_GDRIVE`. |
| Upload UI | `src/app/upload/page.tsx` | Lets admins add Streamable uploads or Google Drive links, depending on `NEXT_PUBLIC_PUBLIC_GDRIVE`. |
| Content API | `src/app/api/content/route.ts` | Reads and writes rows in the Supabase `content` table. |

## Homepage behavior

### Hero and registration

- Logged-out users see **Login** and **Sign Up** buttons. Both open `OtpModal`.
- The "Register for Codesprint" CTA also opens `OtpModal`.
- Logged-in users see an avatar, logout button, and rotating education quotes.
- The logged-in hero CTA scrolls to the `VideoCourses` section by the
  `VideoCourses` element id.
- "Join Community" opens `TELEGRAM_COMMUNITY_URL` in a new tab and shows the
  `public/telegram_popup.webp` hover artwork.

### Sponsor and introduction video

`VideoInfo` is static marketing content:

- Vedam and CodeSprint branding use files under `public/home/videoInfo/`.
- University logos come from `public/home/videoInfo/university-logos.png`.
- The video thumbnail uses `public/home/codesprint-thumbnail.webp`.
- Clicking play swaps the thumbnail for this YouTube embed:
  `https://www.youtube.com/embed/vhf1ApCTKY8?...&autoplay=1`.

### Outcomes, build videos, and course cards

`VideoCourses` mixes static marketing content with database-backed courses:

- Outcome carousel images:
  - `public/home/videoInfo/student-success-outcome-1.webp`
  - `public/home/videoInfo/student-success-outcome-2.webp`
- Year 1 build videos are hardcoded YouTube Shorts IDs in
  `yearOneBuildVideos`.
- Course cards come from `/api/content` and are grouped by `topic`.
- The first video in each topic is used as the card entry point.
- Users without `localStorage.userId` are prompted with `OtpModal` before
  opening a course.
- Logged-in users are routed to `/videos?v={shortcode}`.

## Content data contract

The homepage expects `/api/content` to return:

```json
{
  "data": {
    "Introduction to Programming": [
      {
        "id": "uuid-or-row-id",
        "title": "Variables and Data Types",
        "topic": "Introduction to Programming",
        "shortcode": "streamable-or-drive-id"
      }
    ]
  }
}
```

Important constraints verified in `src/app/api/content/route.ts`:

- `GET /api/content` reads the Supabase `content` table.
- Rows where `topic` is `null` are excluded from the homepage.
- Results are ordered by `topic` and then `created_at`.
- The API groups rows in JavaScript as `{ [topic]: Video[] }`.
- `POST /api/content` inserts `title`, `topic`, `streamableUrl`, `embedCode`,
  and `shortcode`. Operationally, provide at least `title`, `topic`, and
  `shortcode` so the homepage and watch page can render and route correctly.

Example Google Drive content insert:

```json
{
  "title": "Build Your First AI Study Planner",
  "topic": "Build AI Study Planner",
  "streamableUrl": "https://drive.google.com/file/d/<file-id>/view",
  "shortcode": "<file-id>"
}
```

Example Streamable content insert:

```json
{
  "title": "Intro to Programming",
  "topic": "Introduction to Programming",
  "streamableUrl": "https://streamable.com/<shortcode>",
  "shortcode": "<shortcode>"
}
```

## Topic ordering and card templates

`VideoCourses` pins the visible order for known topics:

1. `Introduction to Programming`
2. `Build AI Study Planner`
3. `Web Development`
4. `Prompt Engineering`

Unknown topics are shown after the pinned topics and sorted alphabetically.

Card styling comes from `courseData` and `topicTemplateMap`. If a topic is not
in `topicTemplateMap`, the component falls back to `idx % courseData.length`.
When adding a new flagship topic, update both the display order and template map
so the card artwork remains intentional.

## Video source selection

The watch page embeds the selected video with `VideoPlayerCard`:

- Default behavior uses Streamable:
  `https://streamable.com/e/{shortcode}`.
- When `NEXT_PUBLIC_GDRIVE=google`, the same `shortcode` is treated as a Google
  Drive file id:
  `https://drive.google.com/file/d/{shortcode}/preview`.

The upload page uses a separate flag:

- When `NEXT_PUBLIC_PUBLIC_GDRIVE=google`, admins enter a Google Drive link and
  a shortcode/file id, then the page saves the row through `/api/content`.
- Otherwise, admins upload a video file to Streamable through `/api/upload`.

If switching an environment to Google Drive, set both flags consistently:

```env
NEXT_PUBLIC_GDRIVE=google
NEXT_PUBLIC_PUBLIC_GDRIVE=google
```

## Upload and operational constraints

Streamable upload path:

- UI: `src/app/upload/page.tsx`
- API: `src/app/api/upload/route.ts`
- Required client-side fields: video file and title.
- Optional but recommended field: topic.
- Supported extensions/types: MP4, AVI, MOV, WMV, FLV, WebM.
- API maximum size: 500 MB.
- The upload API polls Streamable up to 20 times with a 3 second interval.
- After Streamable processing succeeds, the API inserts a `content` row with
  `shortcode`, `topic`, `title`, `streamableUrl`, `videoCdnUrl`, `embedCode`,
  and `thumbnailUrl`.

Google Drive path:

- UI requires admin credentials from `NEXT_PUBLIC_ADMIN_USERNAME` and
  `NEXT_PUBLIC_ADMIN_PASSWORD`.
- The saved `shortcode` must be the Drive file id when the player is in Google
  Drive mode.
- Keep the Drive file permissions compatible with embedded preview playback.

## Watch page constraints

- `VideoWatchPageContent` uses `useMediaQuery('(max-width:1200px)')` to show a
  "Desktop Required" message instead of the video player on smaller screens.
- The selected video is found by matching the `v` query string to
  `video.shortcode`.
- The topic accordion expands to the topic that contains the active shortcode.
- Completion writes to `POST /api/progress` with `user_id`, `content_id`, and
  `is_complete`.
- If all videos in a topic are complete, `/api/progress` can return
  `certificateRequired` and `certificateData`; the client then renders
  `CertificateGenerator`.

## Troubleshooting

### Course cards are missing

1. Confirm `/api/content` returns `data`.
2. Check that content rows have a non-null `topic`.
3. Check that each topic has at least one row with `id`, `title`, and
   `shortcode`.
4. Confirm `SUPABASE_URL` and the relevant Supabase key are available to the
   runtime.

### Clicking a course opens the login modal

The click handler checks `localStorage.userId`. Complete OTP login first, then
click the course card again.

### `/videos?v=...` shows skeletons or no matching video

The watch page only matches `v` against `content.shortcode`. Verify the course
card's first video row has the expected shortcode and that the URL uses the same
value.

### Google Drive videos do not play

1. Confirm `NEXT_PUBLIC_GDRIVE=google` for the player.
2. Confirm `NEXT_PUBLIC_PUBLIC_GDRIVE=google` for the upload/admin path.
3. Verify `shortcode` is the Drive file id, not the full share URL.
4. Verify the Drive file can be embedded by the users who need to watch it.

### Streamable uploads finish but do not show on the homepage

1. Check `/api/upload` logs for Supabase insert errors.
2. Confirm the saved row has a non-null `topic`.
3. Confirm the topic appears in `/api/content`.
4. If the topic is new, consider adding it to `topicDisplayOrder` and
   `topicTemplateMap`.
