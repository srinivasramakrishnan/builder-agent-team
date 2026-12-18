# iOS Simulator Demo Video & Screenshot Capture Runbook

Zero-dependency, 100% local/offline capture workflow for **Veena (`qa-veena`)** using Apple's built-in `xcrun simctl`, `xcodebuild` (`XCUITest`), and local `ffmpeg`.

Read the active project's `AGENTS.md` or `docs/PROJECT.md` for the exact `.xcodeproj`, scheme name, and `XCUITest` walkthrough class.

## Prerequisites
- Xcode Command Line Tools (`xcrun simctl`, `xcodebuild`)
- `ffmpeg` on `PATH` (for `.mov` → web/iOS-friendly H.264 `.mp4` trimming & compression)
- A dedicated scripted walkthrough test class (e.g., `AppShellUITests/DemoWalkthroughUITests`) authored by `ios-jessica`.

## Standard Recording Procedure

1. **Pick & Boot Simulator + Set Appearance (`light` or `dark`):**
   ```bash
   UDID="<SIMULATOR_UDID>" # list available via: xcrun simctl list devices available
   xcrun simctl boot "$UDID" 2>/dev/null || true
   xcrun simctl bootstatus "$UDID" -b
   xcrun simctl ui "$UDID" appearance light   # or 'dark'
   ```

2. **Build Once for Testing (avoids recording compile time):**
   ```bash
   xcodebuild -project "<PROJECT_PATH>.xcodeproj" -scheme "<SCHEME>" \
     -destination "platform=iOS Simulator,id=$UDID" \
     build-for-testing
   ```

3. **Start Recording → Run Walkthrough → Graceful `SIGINT` Stop:**
   ```bash
   mkdir -p demo
   xcrun simctl io "$UDID" recordVideo --codec=h264 --force demo/raw-demo.mov &
   REC_PID=$!
   sleep 2

   xcodebuild -project "<PROJECT_PATH>.xcodeproj" -scheme "<SCHEME>" \
     -destination "platform=iOS Simulator,id=$UDID" \
     -only-testing:<UITEST_TARGET>/<UITEST_CLASS>/<TEST_METHOD> \
     test-without-building

   kill -INT "$REC_PID"
   wait "$REC_PID" 2>/dev/null || true
   ```

4. **Trim Lead-In & Encode Clean `.mp4` with `ffmpeg`:**
   ```bash
   ffmpeg -nostdin -y -i demo/raw-demo.mov \
     -c:v libx264 -pix_fmt yuv420p -crf 22 -preset medium -movflags +faststart \
     demo/app-demo.mp4
   rm -f demo/raw-demo.mov
   ```

## Guardrails
- Keep `demo/` in `.gitignore` so large `.mp4` / `.mov` binaries never bloat Git history.
- Always stop `simctl io recordVideo` with `SIGINT` (`kill -INT`), never `SIGKILL`, so the video container header finalizes cleanly.
- Copy final `.mp4` deliverables into the conversation artifact directory when presenting to the user.
