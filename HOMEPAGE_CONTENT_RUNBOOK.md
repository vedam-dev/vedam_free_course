# Homepage Content Runbook

This runbook documents how the public homepage assembles marketing content, course cards, and video playback. It is intended for engineers updating CodeSprint landing-page copy, static assets, or the database-backed course catalog.

## Code map

| Area | Source |
| --- | --- |
| Homepage route | `src/app/page.tsx`, `src/app/home/page.tsx` |
| Section ordering | `src/app/home/client/HomePage.tsx` |
| Hero, auth CTA, community CTA | `src/app/home/client/components/Landing.tsx` |
| Vedam intro and promo video | `src/app/home/client/components/VideoInfo.tsx` |
| Course catalog, outcomes, Year 1 videos | `src/app/home/client/components/VideoCourses.tsx` |
| Course card presentation | `src/components/CourseCard.tsx` |
| Watch page and topic accordion | `src/app/videos/VideoWatchPageContent.tsx` |
| Video embed provider switch | `src/app/videos/VideoPlayerCard.tsx` |
| Content API | `src/app/api/content/route.ts` |
| Upload APIs | `src/app/api/upload/route.ts`, `src/app/api/upload/vimeo/route.ts` |

## Page composition

`HomePage` renders the homepage sections in this order:

1. `Landing`
2. `VideoInfo`
3. `VideoCourses`
4. `Certificate`
5. `Outcomes`
6. `AboutMobileView` on mobile, otherwise `AboutUs`
7. `Faq`

The root `/` route renders the same client `HomePage` and also loads Google Analytics with measurement ID `G-KC46RHD2WJ`.

## Static homepage assets

Most marketing imagery is checked into `public/` and referenced by absolute public paths:

- Hero instructor image: `public/assets/landing-right-instructors.png`
- Hero logo: `public/assets/logo.png`
- Hero gradients: `public/home/GRADIENT.png`, `public/home/GRADIENT-2.png`
- Community hover image: `public/telegram_popup.webp`
- Promo thumbnail: `public/home/codesprint-thumbnail.webp`
- Vedam/CodeSprint partner assets: `public/home/videoInfo/*`
- Course-card instructor images: `public/home/instructors/*`
- Course-card decoration: `public/home/eclipse.png`, `public/home/star.png`

When replacing assets, keep the same public path or update every reference in the component. `next/image` usages in `VideoInfo` and `VideoCourses` include explicit dimensions, so update width and height metadata when changing image dimensions.

## Course catalog architecture

The course catalog is a hybrid of database content and static presentation templates:

1. `VideoCourses` fetches `GET /api/content`.
2. The API reads Supabase table `content`, excludes rows where `topic` is null, sorts by `topic` and `created_at`, and returns videos grouped by topic:

   ```json
   {
     "data": {
       "Introduction to Programming": [
         {
           "id": "content-row-id",
           "title": "Video title",
           "topic": "Introduction to Programming",
           "shortcode": "streamable-or-drive-id"
         }
       ]
     }
   }
   ```

3. `VideoCourses` sorts topic groups with `topicDisplayOrder` first, then alphabetically for unknown topics.
4. Each topic receives a static visual template from `topicTemplateMap`; unknown topics cycle through `courseData` by index.
5. Clicking a course card opens the first video in that topic.

### Topic ordering and templates

Update these arrays in `VideoCourses.tsx` when adding or renaming public modules:

- `topicDisplayOrder`: controls homepage course-card order.
- `topicTemplateMap`: maps exact topic names to static instructor/color templates.
- `courseData`: defines gradient, instructor image, company label, level, duration, and "used by" copy shown by `CourseCard`.

Topic names must match the Supabase `content.topic` value exactly. A renamed topic that is not added to `topicDisplayOrder` still appears, but it is sorted alphabetically after configured topics and may receive a fallback template.

### Required content fields

For a course to work end to end, each `content` row should include:

- `topic`: non-null topic group name.
- `title`: video title shown on the watch page and topic accordion.
- `shortcode`: required for the watch page lookup and video embed.
- `description`: optional text shown under the player.
- `created_at`: controls ordering within each topic.

The homepage card passes the first video's `shortcode` to `/videos?v=...`. Although the click handler falls back to `id` when `shortcode` is missing, the watch page only selects videos by `shortcode`, so rows without `shortcode` will not resolve correctly.

## Adding a new public module

1. Add or upload the video rows into Supabase `content`.
   - Use a shared `topic` value for all videos in the module.
   - Ensure every playable row has a `shortcode`.
   - Insert rows in the intended playback order, or adjust `created_at` ordering.
2. Add the topic name to `topicDisplayOrder` in `VideoCourses.tsx`.
3. Add a matching `topicTemplateMap` entry if the module needs a specific instructor/color template.
4. Add any new instructor image under `public/home/instructors/` and reference it from `courseData`.
5. Test logged-out and logged-in behavior:
   - Logged out: clicking a course opens `OtpModal`.
   - Logged in: clicking a course routes to `/videos?v=<shortcode>`.
6. On desktop, confirm the watch page expands the current topic and plays the selected video.

## Video playback constraints

`VideoPlayerCard` chooses the embed provider from `NEXT_PUBLIC_GDRIVE`:

- `NEXT_PUBLIC_GDRIVE=google`: embeds `https://drive.google.com/file/d/<shortcode>/preview`.
- Any other value or missing variable: embeds `https://streamable.com/e/<shortcode>`.

The watch page intentionally shows a "Desktop Required" state for viewports up to `1200px`. Validate course playback on a desktop-width viewport, not only mobile emulation.

## Upload endpoints

`POST /api/upload` uploads to Streamable and writes the processed video metadata into Supabase `content`.

Required multipart fields:

- `username`
- `password`
- `file`
- `title`

Optional field:

- `topic` (defaults to `default` when omitted after processing)

Constraints verified in code:

- Maximum file size is 500 MB.
- Allowed file types/extensions: MP4, AVI, MOV, WMV, FLV, WebM.
- Streamable processing is polled up to 20 times at 3 second intervals.

`POST /api/upload/vimeo` uploads a file to Vimeo using `VIMEO_CLIENT_ID`, `VIMEO_CLIENT_SECRET`, and `VIMEO_ACCESS_TOKEN`, but it only returns the Vimeo URL; it does not create a `content` row.

`POST /api/content` can also insert content rows directly with JSON fields `title`, `topic`, `streamableUrl`, `embedCode`, and `shortcode`. `PUT`, `PATCH`, and `DELETE` return 405.

## Troubleshooting

### Course card does not appear

- Confirm the row has a non-null `topic`; `GET /api/content` filters null topics out.
- Confirm `/api/content` returns the topic under `data`.
- Check whether the topic is sorted after configured topics because it is missing from `topicDisplayOrder`.

### Card opens OTP instead of video

- The user is not logged in according to `localStorage.userId`.
- Complete the OTP flow or inspect `useOtpModal` and Redux user state if login did not persist.

### Video page shows skeleton or no current video

- Confirm the URL has `?v=<shortcode>`.
- Confirm the `content.shortcode` value matches the URL exactly.
- Avoid relying on `id` as a fallback; the watch page lookup compares `v.shortcode` only.

### Embed loads the wrong provider

- Check `NEXT_PUBLIC_GDRIVE`.
- Use Google Drive file IDs when it is set to `google`.
- Use Streamable shortcodes for the default Streamable embed.

### New topic has the wrong instructor or styling

- Add the exact topic string to `topicTemplateMap`.
- Update `courseData` if the existing templates do not match the module.
- Confirm the instructor image path exists under `public/home/instructors/`.
