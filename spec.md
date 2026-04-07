# Specification

## Summary
**Goal:** Speed up image loading and navigation by enabling browser caching for user-uploaded images, optimizing images before upload, and reducing unnecessary frontend refetching.

**Planned changes:**
- Add HTTP caching headers (e.g., Cache-Control plus ETag/validator) for user-uploaded image responses served from the canister so browsers can reuse cached images and/or receive 304 responses.
- Ensure caching remains correct for newly uploaded images (new uploads should appear immediately and not be blocked by stale caches).
- Add client-side image optimization during upload (downscale large images to a defined maximum dimension and compress) for posts and profile pictures to reduce upload size while keeping acceptable quality.
- Improve perceived navigation speed by prefetching key data (feed after login; profile + posts on profile navigation) and stabilizing React Query behavior to avoid unnecessary refetching/loops.

**User-visible outcome:** Images in the feed/profile load faster on repeat visits (served from cache or validated efficiently), uploads are quicker due to smaller files, and common navigation paths show content sooner with fewer loading spinners.
