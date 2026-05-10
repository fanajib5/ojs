<template>
  <div class="submission-upload-step">
    <h2 class="text-2xl font-bold text-gray-900 mb-2">
      {{ stepTitle }}
    </h2>

    <p class="text-gray-600 mb-6">
      {{ stepDescription }}
    </p>

    <!-- File Requirements -->
    <div v-if="requirements" class="mb-6 p-4 bg-blue-50 border border-blue-200 rounded-lg">
      <h3 class="text-sm font-semibold text-blue-900 mb-2">Requirements:</h3>
      <ul class="list-disc list-inside text-sm text-blue-800 space-y-1">
        <li v-for="(req, index) in requirements" :key="index">{{ req }}</li>
      </ul>
    </div>

    <!-- Main Upload Component -->
    <FileUploader
      ref="uploader"
      v-model="uploadedFiles"
      :multiple="true"
      :accept="acceptedFileTypes"
      :max-size="maxFileSize"
      :max-files="maxFiles"
      :upload-url="uploadUrl"
      :upload-text="uploadText"
      :hint-text="hintText"
      :button-text="buttonText"
      :uploading-message="uploadingMessage"
      :upload-progress-label="uploadProgressLabel"
      :upload-complete-text="uploadCompleteText"
      :upload-error-text="uploadErrorText"
      :files-label="filesLabel"
      :remove-file-aria-label="removeFileAriaLabel"
      @upload-complete="onUploadComplete"
      @upload-error="onUploadError"
    />

    <!-- Genre Selection (if multiple file types allowed) -->
    <div v-if="showGenreSelector && genres.length > 0" class="mt-6">
      <label class="block text-sm font-medium text-gray-700 mb-2">
        File Type <span class="text-red-500">*</span>
      </label>
      <select
        v-model="selectedGenre"
        class="w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
        :disabled="!hasUploadedFile"
      >
        <option value="" disabled>Select file type</option>
        <option v-for="genre in genres" :key="genre.id" :value="genre.id">
          {{ genre.label }}
        </option>
      </select>
      <p v-if="genreDescription" class="mt-1 text-sm text-gray-500">
        {{ genreDescription }}
      </p>
    </div>

    <!-- Additional Info -->
    <div class="mt-6 p-4 bg-gray-50 rounded-lg">
      <div class="flex">
        <svg class="h-5 w-5 text-gray-400 flex-shrink-0 mt-0.5" fill="currentColor" viewBox="0 0 20 20">
          <path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zm-7-4a1 1 0 11-2 0 1 1 0 012 0zM9 9a1 1 0 000 2v3a1 1 0 001 1h1a1 1 0 100-2v-3a1 1 0 00-1-1H9z" clip-rule="evenodd"/>
        </svg>
        <div class="ml-3">
          <h4 class="text-sm font-medium text-gray-900">Tips for uploading</h4>
          <ul class="mt-1 text-sm text-gray-600 list-disc list-inside space-y-1">
            <li>Ensure your file is complete and final before uploading</li>
            <li>Use clear, descriptive file names</li>
            <li>Check that your file is in one of the accepted formats</li>
            <li>Large files may take longer to upload</li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import FileUploader from './FileUploader.vue'

const props = defineProps({
  stepTitle: {
    type: String,
    default: 'Upload Your Submission'
  },
  stepDescription: {
    type: String,
    default: 'Upload the main file for your submission. You can add additional files later.'
  },
  requirements: {
    type: Array,
    default: () => [
      'File must be in PDF, DOC, DOCX, or RTF format',
      'Maximum file size: 10MB',
      'File should not be password protected'
    ]
  },
  acceptedFileTypes: {
    type: String,
    default: '.pdf,.doc,.docx,.rtf,.txt'
  },
  maxFileSize: {
    type: Number,
    default: 10 * 1024 * 1024 // 10MB
  },
  maxFiles: {
    type: Number,
    default: 1
  },
  uploadUrl: {
    type: String,
    required: true
  },
  genres: {
    type: Array,
    default: () => []
  },
  showGenreSelector: {
    type: Boolean,
    default: true
  },
  genreDescription: {
    type: String,
    default: 'Select the type of file you are uploading'
  }
})

const emit = defineEmits(['files-uploaded', 'error'])

// I18n strings (these would come from a translation system)
const uploadText = 'Drag and drop your file here, or click to browse'
const hintText = 'Accepted formats: PDF, DOC, DOCX, RTF, TXT. Max size: 10MB.'
const buttonText = 'Choose File'
const uploadingMessage = 'Uploading...'
const uploadProgressLabel = 'Uploading'
const uploadCompleteText = 'Upload complete'
const uploadErrorText = 'Upload failed. Please try again.'
const filesLabel = 'Uploaded Files'
const removeFileAriaLabel = 'Remove file'

// State
const uploadedFiles = ref([])
const selectedGenre = ref('')
const uploader = ref(null)

// Computed
const hasUploadedFile = computed(() => {
  return uploadedFiles.value.some(f => f.status === 'complete')
})

// Methods
const onUploadComplete = (fileObj) => {
  // If genre is required and not yet selected, auto-select first genre
  if (props.genres.length === 1 && !selectedGenre.value) {
    selectedGenre.value = genres[0].id
  }
  emit('files-uploaded', uploadedFiles.value)
}

const onUploadError = ({ file, error }) => {
  emit('error', { file, error })
}

const getUploadedFiles = () => {
  return uploadedFiles.value
}

const clear = () => {
  uploadedFiles.value = []
  selectedGenre.value = ''
}

const getSelectedGenre = () => {
  return selectedGenre.value
}

const setGenre = (genreId) => {
  selectedGenre.value = genreId
}

// Expose methods
defineExpose({
  getUploadedFiles,
  clear,
  getSelectedGenre,
  setGenre
})
</script>

<!--
  NOTE: Scoped styles are minimal, relying on global Tailwind classes.
  For custom styles, they are included here with scoped attribute.
-->
<style scoped>
/* Additional custom styles if needed */
</style>
