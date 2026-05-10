<template>
  <div class="file-uploader" :class="{ 'is-dragging': isDragging }">
    <!-- Dropzone Area -->
    <div
      class="dropzone"
      role="button"
      tabindex="0"
      :aria-label="ariaLabel"
      @click="triggerFileInput"
      @keydown.enter.prevent="triggerFileInput"
      @keydown.space.prevent="triggerFileInput"
      @dragover.prevent="onDragOver"
      @dragleave.prevent="onDragLeave"
      @drop.prevent="onDrop"
      @focus="onFocus"
      @blur="onBlur"
    >
      <input
        ref="fileInput"
        type="file"
        :multiple="multiple"
        :accept="acceptedFileTypes"
        :disabled="disabled || uploadInProgress"
        class="sr-only"
        @change="onFileSelect"
      />

      <div class="dropzone-content">
        <div class="upload-icon">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-16 w-16 mx-auto text-gray-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M15 13l-3-3m0 0l-3 3m3-3v12" />
          </svg>
        </div>

        <p class="upload-text text-lg font-medium text-gray-700 mb-1">
          {{ uploadText }}
        </p>

        <p class="upload-hint text-sm text-gray-500">
          {{ hintText }}
        </p>

        <button
          v-if="!disabled && !uploadInProgress"
          type="button"
          class="mt-4 px-4 py-2 bg-blue-600 text-white rounded-md hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 transition-colors"
        >
          {{ buttonText }}
        </button>

        <div v-if="uploadInProgress" class="mt-4">
          <div class="flex items-center justify-center space-x-2">
            <svg class="animate-spin h-5 w-5 text-blue-600" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
              <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
              <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
            </svg>
            <span class="text-blue-600 font-medium">{{ uploadingMessage }}</span>
          </div>
        </div>
      </div>
    </div>

    <!-- File List -->
    <div v-if="files.length > 0" class="file-list mt-6">
      <h3 class="text-sm font-medium text-gray-900 mb-3">
        {{ filesLabel }} ({{ files.length }})
      </h3>

      <ul class="space-y-3">
        <li
          v-for="file in files"
          :key="file.id || file.name"
          class="file-item bg-white border border-gray-200 rounded-lg p-4 shadow-sm"
        >
          <div class="flex items-start space-x-3">
            <!-- File Icon/Preview -->
            <div class="file-preview flex-shrink-0">
              <img
                v-if="file.thumbnail && file.type.startsWith('image/')"
                :src="file.thumbnail"
                :alt="file.name"
                class="h-12 w-12 object-cover rounded"
              />
              <div
                v-else
                class="h-12 w-12 flex items-center justify-center bg-gray-100 rounded"
              >
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-gray-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
                </svg>
              </div>
            </div>

            <!-- File Info -->
            <div class="flex-1 min-w-0">
              <div class="flex items-center justify-between">
                <p class="text-sm font-medium text-gray-900 truncate" :title="file.name">
                  {{ file.name }}
                </p>
                <span class="text-xs text-gray-500 ml-2 flex-shrink-0">
                  {{ formatFileSize(file.size) }}
                </span>
              </div>

              <!-- Progress Bar -->
              <div v-if="file.status === 'uploading'" class="mt-2">
                <div class="flex items-center justify-between text-xs text-gray-500 mb-1">
                  <span>{{ uploadProgressLabel }}</span>
                  <span>{{ file.progress }}%</span>
                </div>
                <div class="w-full bg-gray-200 rounded-full h-2">
                  <div
                    class="bg-blue-600 h-2 rounded-full transition-all duration-300"
                    :style="{ width: file.progress + '%' }"
                  ></div>
                </div>
              </div>

              <!-- Status Messages -->
              <div v-if="file.status === 'error'" class="mt-2 text-sm text-red-600 flex items-center">
                <svg class="h-4 w-4 mr-1" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM8.707 7.293a1 1 0 00-1.414 1.414L8.586 10l-1.293 1.293a1 1 0 101.414 1.414L10 11.414l1.293 1.293a1 1 0 001.414-1.414L11.414 10l1.293-1.293a1 1 0 00-1.414-1.414L10 8.586 8.707 7.293z" clip-rule="evenodd"/>
                </svg>
                {{ file.error || uploadErrorText }}
              </div>

              <div v-if="file.status === 'complete'" class="mt-2 text-sm text-green-600 flex items-center">
                <svg class="h-4 w-4 mr-1" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                </svg>
                {{ uploadCompleteText }}
              </div>
            </div>

            <!-- Remove Button -->
            <button
              v-if="!disabled && !uploadInProgress && file.status !== 'uploading'"
              type="button"
              class="remove-btn flex-shrink-0 p-1 text-gray-400 hover:text-red-600 focus:outline-none"
              :aria-label="removeFileAriaLabel"
              @click="removeFile(file)"
            >
              <svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
              </svg>
            </button>
          </div>
        </li>
      </ul>
    </div>

    <!-- Validation Error -->
    <div v-if="error" class="mt-3 p-3 bg-red-50 border border-red-200 rounded-md">
      <div class="flex">
        <svg class="h-5 w-5 text-red-400" fill="currentColor" viewBox="0 0 20 20">
          <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM8.707 7.293a1 1 0 00-1.414 1.414L8.586 10l-1.293 1.293a1 1 0 101.414 1.414L10 11.414l1.293 1.293a1 1 0 001.414-1.414L11.414 10l1.293-1.293a1 1 0 00-1.414-1.414L10 8.586 8.707 7.293z" clip-rule="evenodd"/>
        </svg>
        <p class="ml-3 text-sm text-red-700">{{ error }}</p>
      </div>
    </div>

    <!-- Accessibility: live region for announcements -->
    <div
      v-if="announcement"
      class="sr-only"
      aria-live="polite"
      aria-atomic="true"
    >
      {{ announcement }}
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const props = defineProps({
  modelValue: {
    type: Array,
    default: () => []
  },
  multiple: {
    type: Boolean,
    default: false
  },
  accept: {
    type: String,
    default: ''
  },
  maxSize: {
    type: Number,
    default: 0 // 0 = no limit, in bytes
  },
  maxFiles: {
    type: Number,
    default: 0 // 0 = no limit
  },
  disabled: {
    type: Boolean,
    default: false
  },
  uploadUrl: {
    type: String,
    required: true
  },
  uploadText: {
    type: String,
    default: 'Drag and drop files here, or click to browse'
  },
  hintText: {
    type: String,
    default: 'Supported formats: PDF, DOC, DOCX, RTF'
  },
  buttonText: {
    type: String,
    default: 'Select Files'
  },
  uploadingMessage: {
    type: String,
    default: 'Uploading...'
  },
  uploadProgressLabel: {
    type: String,
    default: 'Upload progress'
  },
  uploadCompleteText: {
    type: String,
    default: 'Upload complete'
  },
  uploadErrorText: {
    type: String,
    default: 'Upload failed'
  },
  filesLabel: {
    type: String,
    default: 'Files'
  },
  removeFileAriaLabel: {
    type: String,
    default: 'Remove file'
  }
})

const emit = defineEmits(['update:modelValue', 'upload-complete', 'upload-error'])

// State
const fileInput = ref(null)
const isDragging = ref(false)
const isFocused = ref(false)
const uploadInProgress = ref(false)
const error = ref('')
const announcement = ref('')
const files = ref([]) // { id, file, name, size, type, progress, status, error, thumbnail }

// Computed
const ariaLabel = computed(() => {
  return `${props.uploadText}. ${props.hintText}`
})

const acceptedFileTypes = computed(() => {
  return props.accept || '.pdf,.doc,.docx,.rtf,.txt,.jpg,.jpeg,.png,.gif'
})

// Methods
const triggerFileInput = () => {
  if (!props.disabled && !uploadInProgress.value) {
    fileInput.value?.click()
  }
}

const onFocus = () => {
  isFocused.value = true
}

const onBlur = () => {
  isFocused.value = false
}

const onDragOver = (e) => {
  e.dataTransfer.dropEffect = 'copy'
  isDragging.value = true
}

const onDragLeave = (e) => {
  // Only set false if leaving the dropzone (not entering a child)
  if (!e.currentTarget.contains(e.relatedTarget)) {
    isDragging.value = false
  }
}

const onDrop = (e) => {
  isDragging.value = false
  const droppedFiles = Array.from(e.dataTransfer.files)
  handleFiles(droppedFiles)
}

const onFileSelect = (e) => {
  const selectedFiles = Array.from(e.target.files || [])
  handleFiles(selectedFiles)
  // Reset input
  e.target.value = ''
}

const handleFiles = (newFiles) => {
  error.value = ''

  // Validate max files
  if (props.maxFiles > 0 && files.value.length + newFiles.length > props.maxFiles) {
    error.value = `Maximum ${props.maxFiles} file(s) allowed`
    return
  }

  // Validate each file
  for (const file of newFiles) {
    const validation = validateFile(file)
    if (validation !== true) {
      error.value = validation
      continue
    }

    // Initialize file object
    const fileObj = {
      id: generateId(),
      file,
      name: file.name,
      size: file.size,
      type: file.type,
      progress: 0,
      status: 'pending',
      error: null
    }

    // Generate preview for images
    if (file.type.startsWith('image/')) {
      generatePreview(file, fileObj)
    }

    files.value.push(fileObj)
    uploadFile(fileObj)
  }

  emitUpdate()
}

const validateFile = (file) => {
  // Check file type
  if (props.accept) {
    const acceptedTypes = props.accept.split(',').map(t => t.trim().replace('.', ''))
    const fileExt = '.' + file.name.split('.').pop().toLowerCase()
    const fileMime = file.type

    // Simple validation: check extension or mime type
    const isValidType = acceptedTypes.some(type => {
      if (type.startsWith('.')) {
        return fileExt === type.toLowerCase()
      } else {
        return fileMime === type
      }
    })

    if (!isValidType) {
      return `File type not allowed: ${file.name}`
    }
  }

  // Check file size
  if (props.maxSize > 0 && file.size > props.maxSize) {
    return `File too large: ${file.name} (max ${formatFileSize(props.maxSize)})`
  }

  return true
}

const generatePreview = (file, fileObj) => {
  const reader = new FileReader()
  reader.onload = (e) => {
    fileObj.thumbnail = e.target.result
  }
  reader.readAsDataURL(file)
}

const generateId = () => {
  return 'file_' + Math.random().toString(36).substr(2, 9)
}

const uploadFile = async (fileObj) => {
  uploadInProgress.value = true
  fileObj.status = 'uploading'

  const formData = new FormData()
  formData.append('uploadedFile', fileObj.file)

  try {
    const xhr = new XMLHttpRequest()

    xhr.upload.addEventListener('progress', (e) => {
      if (e.lengthComputable) {
        fileObj.progress = Math.round((e.loaded / e.total) * 100)
      }
    })

    xhr.addEventListener('load', () => {
      if (xhr.status >= 200 && xhr.status < 300) {
        const response = JSON.parse(xhr.responseText)
        if (response.status && response.uploadedFile) {
          fileObj.status = 'complete'
          fileObj.id = response.uploadedFile.id
          fileObj.temporaryFileId = response.uploadedFile.temporaryFileId
          makeAnnouncement(`File uploaded: ${fileObj.name}`)
          emitUpdate()
          emit('upload-complete', fileObj)
        } else {
          handleUploadError(fileObj, response.content || 'Upload failed')
        }
      } else {
        handleUploadError(fileObj, `Server error: ${xhr.status}`)
      }
      checkAllUploadsComplete()
    })

    xhr.addEventListener('error', () => {
      handleUploadError(fileObj, 'Network error during upload')
      checkAllUploadsComplete()
    })

    xhr.addEventListener('abort', () => {
      fileObj.status = 'pending'
      uploadInProgress.value = false
    })

    xhr.open('POST', props.uploadUrl)
    xhr.setRequestHeader('X-Csrf-Token', getCsrfToken())
    xhr.send(formData)

  } catch (err) {
    handleUploadError(fileObj, err.message)
    checkAllUploadsComplete()
  }
}

const handleUploadError = (fileObj, message) => {
  fileObj.status = 'error'
  fileObj.error = message
  error.value = message
  makeAnnouncement(`Upload failed: ${fileObj.name}`)
  emit('upload-error', { file: fileObj, error: message })
}

const checkAllUploadsComplete = () => {
  const anyUploading = files.value.some(f => f.status === 'uploading')
  uploadInProgress.value = anyUploading
}

const removeFile = (fileObj) => {
  const index = files.value.findIndex(f => f.id === fileObj.id)
  if (index > -1) {
    files.value.splice(index, 1)
    emitUpdate()
  }
}

const emitUpdate = () => {
  // Emit only completed files with their temporaryFileId
  const uploadedFiles = files.value
    .filter(f => f.status === 'complete')
    .map(f => ({
      id: f.id,
      name: f.name,
      temporaryFileId: f.temporaryFileId
    }))
  emit('update:modelValue', uploadedFiles)
}

const formatFileSize = (bytes) => {
  if (bytes === 0) return '0 Bytes'
  const k = 1024
  const sizes = ['Bytes', 'KB', 'MB', 'GB']
  const i = Math.floor(Math.log(bytes) / Math.log(k))
  return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i]
}

const getCsrfToken = () => {
  // Try common CSRF token locations
  const meta = document.querySelector('meta[name="csrf-token"]')
  if (meta) return meta.content

  const input = document.querySelector('input[name="csrfToken"]')
  if (input) return input.value

  return ''
}

const makeAnnouncement = (message) => {
  announcement.value = message
  setTimeout(() => {
    announcement.value = ''
  }, 1000)
}

const clearFiles = () => {
  files.value = []
  error.value = ''
  emitUpdate()
}

const getAllFiles = () => {
  return files.value.map(f => ({
    id: f.id,
    file: f.file,
    name: f.name,
    size: f.size,
    type: f.type,
    status: f.status
  }))
}

// Expose methods for parent component
defineExpose({
  clearFiles,
  getAllFiles
})

onMounted(() => {
  // Initialize with any existing files from modelValue
  if (props.modelValue && props.modelValue.length > 0) {
    files.value = props.modelValue.map(f => ({
      ...f,
      status: 'complete',
      progress: 100
    }))
  }
})
</script>

<style scoped>
.file-uploader {
  @apply w-full;
}

.dropzone {
  @apply border-2 border-dashed border-gray-300 rounded-lg p-8 text-center
         cursor-pointer transition-colors duration-200
         focus:outline-none focus:ring-4 focus:ring-blue-100;
}

.dropzone:hover {
  @apply border-blue-400 bg-blue-50;
}

.dropzone:focus {
  @apply border-blue-500;
}

.dropzone.is-dragging {
  @apply border-blue-500 bg-blue-100 scale-[1.02];
}

.dropzone-content {
  @apply flex flex-col items-center justify-center;
}

.file-list {
  @apply w-full;
}

.file-item {
  @apply transition-shadow duration-200;
}

.file-item:hover {
  @apply shadow-md;
}

.remove-btn {
  @apply rounded-full hover:bg-red-100 focus:bg-red-100;
}

/* Loading spinner animation */
@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.animate-spin {
  animation: spin 1s linear infinite;
}
</style>
