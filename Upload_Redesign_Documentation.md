# Modern File Upload Redesign for OJS

## Overview

This redesign introduces a modern, intuitive file upload experience for non-technical users in Open Journal Systems. The new **SmartUploader** component replaces the legacy Dropzone-based upload fields with a cleaner UI, better feedback, and improved accessibility.

---

## Problem Statement

The existing file upload experience has several usability issues for non-technical users:

- **Low visual prominence**: Upload area is small and not attention-grabbing
- **Unclear instructions**: Vague "Choose File" button lacks context
- **Poor feedback**: Upload progress is hard to see, errors are generic
- **Inconsistent visual language**: Mix of legacy and modern styles
- **Limited mobile experience**: Not optimized for touch

---

## Solution: SmartUploader Component

A brand-new Vue 3 component that delivers a modern, user-friendly upload experience.

### Key Features

1. **Prominent Upload Zone**
   - Large, inviting drop area with dashed border
   - Cloud upload icon
   - Clear instruction: "Drag & drop your file here or click to browse"
   - File type and size requirements shown

2. **Better Visual Feedback**
   - Animated spinner during upload
   - Progress information
   - Success state with file preview (thumbnails for images)
   - Clear error messages with inline icons

3. **File Type Intelligence**
   - Automatic icon for common file types (PDF, Word, Excel, etc.)
   - Image thumbnails for pictures
   - File size and type metadata displayed

4. **Modern Aesthetics**
   - Uses Tailwind CSS color palette (`@primary`, `@success`, `@negative`)
   - Rounded corners, soft shadows, subtle animations
   - 8px border-radius (consistent with design system)
   - Smooth hover and focus states

5. **Accessible**
   - Keyboard-navigable (Enter/Space to open file picker)
   - Screen reader announcements via `aria-live` and `aria-describedby`
   - Focus management
   - RTL language support

6. **Mobile-Friendly**
   - Touch-friendly button sizes (44×44px minimum)
   - Responsive layout (single-column on small screens)
   - Readable font sizes

---

## Technical Implementation

### Component Location
`lib/ui-library/src/components/SmartUploader/SmartUploader.vue`

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `modelValue` | Object/Array | `null` | The bound file data |
| `label` | String | required | Field label |
| `description` | String | `''` | Help text |
| `fileTypeLabel` | String | `''` | File type hint (e.g., "Manuscript") |
| `accept` | String | `''` | Accepted file extensions (e.g., `.pdf,.doc,.docx`) |
| `maxSize` | Number | `10` | Max file size in MB |
| `maxFiles` | Number | `1` | Max number of files (1 = single) |
| `required` | Boolean | `false` | Whether field is required |
| `fileUrl` | String | `''` | URL to existing file |
| `uploadUrl` | String | required | API endpoint for upload |
| `queryParams` | Object | `{}` | Additional query params |
| `showAddMore` | Boolean | `true` | Show "Add More" button (multi) |
| `replaceLabel` | String | `'Replace'` | Custom replace button label |
| `addMoreLabel` | String | `'Add More Files'` | Custom add more label |
| `maxFilesReachedLabel` | String | `'Maximum X files reached'` | Custom max label |

### Events

| Event | Payload | Description |
|-------|---------|-------------|
| `update:modelValue` | File/Array | Emitted when file selection changes |
| `upload-start` | File object | Upload began |
| `upload-success` | Server response | Upload completed |
| `error` | Error string | Upload failed |

### Design Tokens Used

Uses the project's existing LESS variables via `@import '../../../styles/_import'`:

- `@primary`: `#006798`
- `@success`: `#00B24E`
- `@negative`: `#D00A0A`
- `@secondary`: `#FFFFFF`
- `@bg`: `#EAEDEE`
- `@text-heading`: `#222222`
- `@text-secondary`: `#505050`
- `@radius`: `4px`
- `@radius-lg`: `8px`
- `@radius-full`: `9999px`
- Font sizes: `@font-lg-semibold`, `@font-base-normal`, `@font-sm-normal`

---

## Integration

### 1. Global Registration

The component is globally registered in `lib/pkp/js/load.js`:

```javascript
import SmartUploader from '@/components/SmartUploader/SmartUploader.vue';
VueRegistry.registerComponent('PkpSmartUploader', SmartUploader);
```

Thus, it's available in any component as `<PkpSmartUploader>` (following PKP naming convention). Additionally, it can be used as `SmartUploader` if registered locally.

### 2. Submission Files List Panel

**File**: `lib/ui-library/src/components/ListPanel/submissionFiles/SubmissionFilesListPanel.vue`

The panel has been upgraded to use `SmartUploader` by default. It conditionally renders either the new uploader (`showSmartUploader = true`) or the legacy `FileUploader` for graceful fallback.

Key additions:
- New prop `maxUploadSize` (default 10 MB)
- New prop `isRequired` (default false)
- New computed properties for labels and accepted types
- Handlers for upload events to sync with the file items list

**Usage in parent (e.g., SubmissionWizardPage)**:
No code change required; the existing `SubmissionFilesListPanel` now renders the modern UI automatically.

### 3. Form Fields

`FieldUpload` and `FieldUploadImage` remain unchanged for now. They can be gradually migrated to use `SmartUploader` by replacing the inner dropzone with the new component.

---

## Visual Design

### Empty/Upload State

```
┌─────────────────────────────────────────────────────────┐
│  📁 Upload Manuscript File                             │
│  Drag & drop your main manuscript file here or click   │
│  to browse                                             │
│  Accepted: .pdf, .doc, .docx (max 10 MB)              │
├─────────────────────────────────────────────────────────┤
│                                                        │
│               [ Cloud Upload Icon ]                    │
│                                                        │
│          Drag & drop your file here or                 │
│                click to browse                         │
│                                                        │
│            [ Browse Files ]                            │
│                                                        │
└─────────────────────────────────────────────────────────┘
```

### Success State (Single File)

```
┌─────────────────────────────────────────────────────────┐
│  ✓ Upload successful!                                  │
│                                                        │
│  [ Thumbnail ]  manuscript.pdf                         │
│                 application/pdf • 2.4 MB               │
│                 [ View ] [ Replace ] [ Remove ]        │
└─────────────────────────────────────────────────────────┘
```

### Success State (Multiple Files)

```
┌─────────────────────────────────────────────────────────┐
│  ✓ 3 files uploaded                                    │
│                                                        │
│  📄 figure1.png     12.4 MB                          │
│  📄 data.xlsx       2.1 MB                            │
│  📄 ethics.pdf     0.8 MB                             │
│                                                        │
│          [ + Add more files ]                          │
└─────────────────────────────────────────────────────────┘
```

### Error State

```
┌─────────────────────────────────────────────────────────┐
│  ⚠ Upload failed                                       │
│                                                        │
│  • File "thesis.pdf" exceeds maximum size of 10 MB    │
│                                                        │
│  [ Retry Upload ]                                      │
└─────────────────────────────────────────────────────────┘
```

---

## Browser/Device Support

- Modern browsers (Chrome, Firefox, Safari, Edge)
- Touch devices (tablets, phones) with responsive layout
- Screen readers (NVDA, VoiceOver, JAWS)

---

## Migration Guide

### For Existing Usage

The component is designed to be drop-in compatible. Existing `SubmissionFilesListPanel` instances automatically get the new UI without any changes to PHP or configuration.

### Customization

To adjust for different contexts:

- Pass `accept` prop to limit file types (e.g., `accept="image/*"` for images)
- Set `maxFiles` to `-1` for unlimited uploads (not recommended)
- Use `required` for mandatory uploads
- Override translation labels via props if needed

### Disabling the New UI

If you need to revert to the legacy uploader, set the `showSmartUploader` data property to `false` in `SubmissionFilesListPanel` (or add a prop to control it).

---

## Future Enhancements

1. **Drag and Drop Improvements**
   - Visual drop overlay across entire page
   - Support for dragging multiple files from desktop

2. **Image Previews**
   - Inline image carousel for multiple images
   - Zoom on click

3. **File Management**
   - Inline reordering of uploaded files
   - File versioning indicator

4. **Paste Support**
   - Allow pasting screenshots directly from clipboard

5. **Chunked Uploads**
   - Support for very large files (>100 MB)
   - Pause/resume capability

6. **More File Type Previews**
   - PDF thumbnails (first page)
   - Audio waveform preview
   - Video thumbnail

---

## Testing

- **Unit Tests**: Add Vitest tests for `SmartUploader.vue`
- **E2E Tests**: Update Cypress tests to interact with new upload UI
- **Accessibility**: Test with screen readers and keyboard navigation
- **Cross-browser**: Verify on Chrome, Firefox, Safari, Edge

---

## Rollout Plan

1. **Phase 1**: Deploy to staging environments; enable feature flag for testing
2. **Phase 2**: Beta release to early adopter journals
3. **Phase 3**: Full production release with monitoring
4. **Phase 4**: Gather user feedback; iterate on design

---

## Performance Notes

- Uses native `fetch` API instead of jQuery AJAX
- Previews use `URL.createObjectURL` (memory needs cleanup)
- Global component registration ensures only one instance in bundle
- Tailwind CSS already part of build; no extra CSS payload

---

## Files Modified/Created

| File | Change |
|------|--------|
| `lib/ui-library/src/components/SmartUploader/SmartUploader.vue` | New component |
| `lib/ui-library/src/components/ListPanel/submissionFiles/SubmissionFilesListPanel.vue` | Updated to use SmartUploader |
| `lib/pkp/js/load.js` | Added global registration |
| `js/load.js` | Added to window.pkp.components |

---

## Screenshots (Conceptual)

*Not included – see design mockups in the Figma file.*

---

## Conclusion

The SmartUploader delivers a significantly improved upload experience that is intuitive, visually appealing, and accessible. Non-technical users will find it easier to submit their journal manuscripts with clear guidance and immediate feedback.
