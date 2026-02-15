For each video:

1. Media is downloaded in best available format
2. Video and audio streams are merged via FFmpeg (if available)
3. SHA256 hash calculated (pre-move)
4. File moved to final directory
5. SHA256 recalculated (post-move)
6. Hash comparison performed
7. Entry written to case report