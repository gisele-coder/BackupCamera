# Implementation Plan: Multi-Folder Backup ("Outros")

Extend the app to allow backup and cleanup of various media folders beyond the default DCIM/Camera, including WhatsApp, Telegram, Instagram, and Downloads.

## Proposed Changes

### UI Enhancement
- Replace the simple layout with a `BottomNavigationView` or a `TabLayout` to switch between **Câmera** and **Outros**.
- The "Outros" screen will display a list of detectable folders with checkboxes or a "Backup All Others" button.

### Folder Detection Logic
- Implement a scanner that looks for media in:
    - `Pictures/` (Instagram, Twitter, etc.)
    - `Movies/` (Screen recordings)
    - `Download/`
    - `Android/media/com.whatsapp/WhatsApp/Media/` (WhatsApp Business and Personal)
    - `Telegram/`

### Backup Engine Updates
- Modify `BackupService.kt` to accept a list of target directories or a "Mode" flag.
- Update the server-side `server.py` to handle files from these different roots (the current relative path logic should already work, but it's good to verify).

## Verification Plan

### Manual Verification
1. **Navigation**: Verify switching between "Câmera" and "Outros" tabs works.
2. **Detection**: Confirm that the app correctly identifies folders that exist on the device.
3. **Backup "Outros"**: Run a backup of a specific "Outros" folder and verify it appears on the PC under the correct subdirectory.
4. **Cleanup "Outros"**: Verify that the cleanup command only affects the selected "Outros" folders and not the main DCIM folder (unless specified).
