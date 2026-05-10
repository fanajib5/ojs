# Modern Upload Component Redesign

## Design Goals for Non-Technical Users

### 1. **Clear Visual Hierarchy**
- Prominent upload area with clear affordance
- Visual drag-and-drop zone with dashed border + cloud icon
- Instructional text: "Drag & drop files here or click to browse"
- File type and size hints prominently displayed

### 2. **Better Upload Feedback**
- Animated progress bar with percentage
- Uploading state indicator with animated spinner
- Success animation (checkmark) on completion
- Clear error messages with helpful suggestions

### 3. **Enhanced File Preview**
- Thumbnail preview for images (actual image)
- File type icon for non-images (PDF, DOC, etc.)
- File name, size, and type clearly shown
- Quick actions: remove, view (if applicable)

### 4. **Modern, Clean Aesthetics**
- Use Tailwind utilities for consistent spacing
- Soft shadows and rounded corners (8px radius)
- Subtle animations (fade-in, hover states)
- Successful upload state visually distinct

### 5. **Accessibility**
- Keyboard-navigable (tab to upload button)
- Screen reader announcements for status changes
- Focus management
- Aria labels and descriptions

### 6. **Mobile-Friendly**
- Touch-friendly button sizes (min 44×44px)
- Responsive layout that works on small screens
- Optimized for both mouse and touch

---

## Proposed Component: `SmartUploader.vue`

### Features

**Single File Upload Mode:**
```
┌─────────────────────────────────────┐
│  📁  Upload Your Journal File        │
│  Drag & drop your manuscript file    │
│  or click to browse                  │
│  Supported: PDF, DOC, DOCX (max 10MB)│
├─────────────────────────────────────┤
│  [ Drop zone + visual feedback ]     │
│                                     │
│  ✓ manuscript.pdf uploaded          │
│  [ Remove ] [ View ]                │
└─────────────────────────────────────┘
```

**Multi-File Upload Mode (supplementary files):**
```
┌─────────────────────────────────────┐
│  📁  Upload Supplementary Files      │
│  Add figures, data sheets, etc.      │
├─────────────────────────────────────┤
│  [ Drop zone with count badge ]      │
│                                     │
│  Files uploaded (3):                │
│  ├─ figure1.png ✓  12.4 MB         │
│  ├─ data.xlsx ✓   2.1 MB           │
│  ├─ ethics.pdf ✓  0.8 MB           │
│  └─ [ + Add more files ]            │
└─────────────────────────────────────┘
```

### UI States

1. **Empty State** - Dropzone with upload prompt
2. **Dragging State** - Visual feedback when dragging file over
3. **Uploading State** - Progress bar with percentage + cancel option
4. **Success State** - File preview with checkmark + actions
5. **Error State** - Clear error message + retry/re-upload option

### Color Palette (existing brand colors)

- **Primary**: `#006798` (upload button, progress bar)
- **Success**: `#00B24E` (checkmark, success states)
- **Attention/Error**: `#D00A0A` (error messages)
- **Background**: `#EAEDEE` (page), `#FFFFFF` (upload card)
- **Text**: `#222222` (primary), `#505050` (secondary)

### Typography Scale

- Heading: `text-lg-bold` (14px, bold) - Section labels
- Body: `text-base-normal` (12px, normal) - Instructions
- Fine: `text-sm-normal` (11px, normal) - File metadata

---

## Technical Implementation

### SmartUploader Component Props

```javascript
props: {
  apiUrl: String,           // Upload endpoint
  accept: String,           // File types: '.pdf,.doc,.docx'
  maxSize: Number,          // Max file size in MB
  maxFiles: Number,         // Max files allowed (1 = single)
  label: String,            // Section label
  description: String,      // Help text
  fileTypeLabel: String,    // "Journal Manuscript", "Figure", etc.
  fileStage: Number,        // Submission file stage
  genres: Array,            // Available file genres
  modelValue: Array/Object, // Bound file(s)
}
```

### Key Design Changes

#### Before (Current FieldUpload):
- Small button, low visual prominence
- Generic "Choose File" label
- Inline progress bar, hard to see
- Previews in cramped space

#### After (SmartUploader):
- Full-width card with generous padding (p-6)
- Icon + heading for clear purpose
- Large dropzone (min-height 200px)
- Prominent button: "Browse Files" or "Upload"
- Success state as file card with action buttons
- Clear file type/size requirements near upload

---

## Integration Points

This redesign will apply to:

1. **Submission Wizard - Upload Step** (`SubmissionFilesListPanel`)
2. **Article Galleys Form** (`FieldUploadImage`)
3. **Issue Cover Image Upload**
4. **Any other file upload form field**

---

## Implementation Plan

1. Create `SmartUploader.vue` component with all states
2. Replace `FieldUpload` usage in key forms with `SmartUploader`
3. Update submission wizard to use new component
4. Add file type validation and size display
5. Ensure backward compatibility with existing API
6. Test with screen readers and mobile devices
7. Update translation strings for new UI labels
