<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { useQuery, useQueryClient } from '@tanstack/vue-query'
import { CloudUpload, FileCheck2, FileImage, LoaderCircle, RotateCcw, ScanText, ShieldAlert, UploadCloud } from 'lucide-vue-next'
import BaseButton from '@/components/ui/BaseButton.vue'
import FormField from '@/components/ui/FormField.vue'
import PanelCard from '@/components/ui/PanelCard.vue'
import StatePanel from '@/components/ui/StatePanel.vue'
import StatusBadge from '@/components/ui/StatusBadge.vue'
import { api } from '@/services/api'
import { getApiErrorMessage } from '@/services/api/http'
import { useAuthStore } from '@/stores/auth'
import { useToastStore } from '@/stores/toast'
import { formatDateTime } from '@/utils/format'

type SubmittedFile = { fileName: string; documentId: string; versionId: string; status: string }
const auth = useAuthStore(); const toast = useToastStore(); const queryClient = useQueryClient()
const files = ref<File[]>([]); const category = ref('SPO')
const submittedFiles = ref<SubmittedFile[]>([])
const uploadFailures = ref<Array<{ fileName: string; error: string }>>([])
const progress = ref(0); const error = ref(''); const busy = ref(false)
const adminCanUpload = computed(() => auth.role === 'ADMIN_SPI')
const terminalStatuses = ['ACTIVE', 'READY_FOR_REVIEW', 'NEEDS_MANUAL_REVIEW', 'FAILED', 'EXTRACTED']
const processQuery = useQuery({
  queryKey: computed(() => ['documents', 'batch-process-status', submittedFiles.value.map((item) => item.documentId)]),
  queryFn: async () => Promise.all(submittedFiles.value.map(async (item) => ({ item, versions: await api.documentVersions(item.documentId) }))),
  enabled: computed(() => submittedFiles.value.length > 0),
  refetchInterval: (query) => {
    const rows = query.state.data || []
    if (!rows.length) return false
    return rows.every((row: any) => terminalStatuses.includes(String(row.versions?.[0]?.status || '').toUpperCase())) ? false : 4000
  },
})
const processRows = computed(() => processQuery.data.value || [])
const activeCount = computed(() => processRows.value.filter((row: any) => !terminalStatuses.includes(String(row.versions?.[0]?.status || '').toUpperCase())).length)
const terminal = computed(() => processRows.value.length > 0 && activeCount.value === 0)
watch(processRows, async (rows) => {
  if (rows.length && activeCount.value === 0) await queryClient.invalidateQueries({ queryKey: ['documents'] })
})

function acceptFiles(incoming: File[]) {
  files.value = incoming.slice(0, 10)
  error.value = incoming.length > 10 ? 'Maksimal 10 file dalam satu batch; 10 file pertama dipilih.' : ''
}
function pickFiles(event: Event) { const target = event.target as HTMLInputElement; acceptFiles(Array.from(target.files || [])); target.value = '' }
function dropFiles(event: DragEvent) { acceptFiles(Array.from(event.dataTransfer?.files || [])) }
async function submit() {
  error.value = ''; progress.value = 0; submittedFiles.value = []; uploadFailures.value = []
  if (!adminCanUpload.value) { error.value = 'Upload dokumen acuan hanya tersedia untuk Admin SPI.'; return }
  if (!files.value.length) { error.value = 'Pilih minimal satu file PDF.'; return }
  const invalidFile = files.value.find((item) => item.type !== 'application/pdf' || item.size > 20 * 1024 * 1024)
  if (invalidFile) { error.value = `File ${invalidFile.name} tidak valid. Format harus PDF dan ukuran maksimal 20 MB per file.`; return }
  busy.value = true
  try {
    const result = await api.uploadReferenceBatch(files.value, category.value, (completed, total) => { progress.value = Math.round(completed * 100 / total) })
    submittedFiles.value = result.items.filter((item: any) => item.success).map((item: any) => ({ fileName: item.fileName, documentId: item.documentId, versionId: item.versionId, status: item.status }))
    uploadFailures.value = [...result.uploadFailures, ...result.items.filter((item: any) => !item.success).map((item: any) => ({ fileName: item.fileName, error: item.error }))]
    await queryClient.invalidateQueries({ queryKey: ['documents'] })
    files.value = []
    const failed = result.failed + result.uploadFailures.length
    toast.show({ kind: result.succeeded ? 'success' : 'error', title: failed ? 'Batch selesai dengan sebagian kendala' : 'Dokumen dikirim untuk diproses', description: `${result.succeeded} file berhasil masuk antrean${failed ? `, ${failed} gagal` : ''}.` })
    if (submittedFiles.value.length) await processQuery.refetch()
  } catch (err) { error.value = getApiErrorMessage(err); toast.show({ kind: 'error', title: 'Upload tidak berhasil', description: error.value }) }
  finally { busy.value = false }
}
async function retry(documentId: string) { try { await api.reprocessDocument(documentId); await processQuery.refetch() } catch (err) { toast.show({ kind: 'error', title: 'Tidak dapat memulai ulang proses', description: getApiErrorMessage(err) }) } }
</script>

<template>
  <div class="space-y-6">
    <div class="flex flex-col justify-between gap-4 sm:flex-row sm:items-end"><div><div class="mb-2 inline-flex items-center gap-2 text-[10px] font-bold uppercase tracking-[.15em] text-blue-600"><ScanText class="size-4" />Ekstraksi dokumen</div><h1 class="text-2xl font-bold tracking-tight text-navy-950">OCR Dokumen</h1><p class="mt-1.5 max-w-2xl text-sm leading-6 text-slate-500">Unggah hingga 10 file SPO atau Permenkes sekaligus untuk ekstraksi teks dan indexing.</p></div></div>
    <div v-if="!adminCanUpload" class="flex items-start gap-3 rounded-2xl border border-amber-200 bg-amber-50 p-4 text-xs leading-5 text-amber-900"><ShieldAlert class="mt-0.5 size-4 shrink-0" /><p>Upload dokumen acuan hanya tersedia untuk <b>Admin SPI</b>. Anggota dapat mengunggah laporan melalui halaman Laporan & Evaluasi.</p></div>
    <section class="grid gap-5 xl:grid-cols-[minmax(0,1fr)_420px]">
      <PanelCard title="Unggah dokumen acuan" description="Nama dokumen akan diambil otomatis dari nama setiap file. Pilih maksimal 10 PDF, ukuran maksimal 20 MB per file.">
        <form class="space-y-5" @submit.prevent="submit">
          <FormField label="Jenis dokumen" for-id="ocr-category" required><select id="ocr-category" v-model="category" class="field-input"><option value="SPO">SPO</option><option value="PERMENKES">Permenkes / Peraturan</option></select></FormField>
          <label class="flex min-h-48 cursor-pointer flex-col items-center justify-center rounded-2xl border-2 border-dashed border-blue-200 bg-blue-50/50 p-6 text-center transition hover:border-blue-400 hover:bg-blue-50" @dragover.prevent @drop.prevent="dropFiles"><input type="file" accept=".pdf,application/pdf" multiple class="sr-only" @change="pickFiles" /><span class="mb-3 grid size-12 place-items-center rounded-2xl bg-white text-blue-600 shadow-sm"><CloudUpload class="size-6" /></span><span class="text-sm font-semibold text-slate-800">Tarik beberapa file ke area ini</span><span class="mt-1.5 text-xs text-slate-500">atau pilih file dari perangkat · PDF · Maks. 10 file</span></label>
          <div v-if="files.length" class="space-y-2"><div class="flex items-center justify-between text-xs font-semibold text-slate-700"><span>{{ files.length }} file dipilih</span><button type="button" class="text-blue-600 hover:underline" @click="files = []">Hapus pilihan</button></div><ul class="max-h-48 space-y-1.5 overflow-y-auto rounded-xl border border-slate-100 p-2"><li v-for="file in files" :key="`${file.name}-${file.size}-${file.lastModified}`" class="flex items-center justify-between gap-3 rounded-lg bg-slate-50 px-3 py-2 text-[11px]"><span class="truncate text-slate-700">{{ file.name }}</span><span class="shrink-0 text-slate-400">{{ (file.size / 1024 / 1024).toFixed(2) }} MB</span></li></ul></div>
          <div v-if="busy" class="space-y-2"><div class="flex justify-between text-[11px] text-slate-500"><span>Mengunggah file ({{ Math.round(progress * files.length / 100) }} dari {{ files.length }})</span><span>{{ progress }}%</span></div><div class="h-2 overflow-hidden rounded-full bg-slate-100"><div class="h-full rounded-full bg-blue-600 transition-all" :style="{ width: `${progress}%` }" /></div></div>
          <div v-if="error" class="rounded-xl border border-red-200 bg-red-50 px-4 py-3 text-xs text-red-700" role="alert">{{ error }}</div>
          <div class="flex flex-wrap items-center justify-between gap-3 border-t border-slate-100 pt-4"><p class="max-w-md text-[10px] leading-5 text-slate-400">Setiap file menjadi dokumen acuan tersendiri dan diproses secara terpisah.</p><BaseButton type="submit" :disabled="busy || !adminCanUpload || !files.length"><LoaderCircle v-if="busy" class="size-4 animate-spin" /><UploadCloud v-else class="size-4" />{{ busy ? 'Mengunggah…' : `Unggah ${files.length || ''} file` }}</BaseButton></div>
        </form>
      </PanelCard>
      <div class="space-y-5">
        <PanelCard title="Status proses" description="Status ekstraksi dan indexing masing-masing file.">
          <StatePanel v-if="!submittedFiles.length" state="empty" title="Belum ada proses aktif" description="Status setiap file yang diunggah akan muncul di sini." />
          <StatePanel v-else-if="processQuery.isPending.value" state="loading" title="Memeriksa status" />
          <StatePanel v-else-if="processQuery.isError.value" state="error" :description="getApiErrorMessage(processQuery.error.value)" />
          <div v-else class="space-y-3"><div v-if="activeCount" class="flex items-center gap-2 rounded-xl bg-blue-50 px-3 py-2.5 text-[11px] text-blue-800"><LoaderCircle class="size-4 animate-spin" />{{ activeCount }} file masih diekstrak atau diindeks.</div><div v-else-if="terminal" class="flex items-center gap-2 rounded-xl bg-emerald-50 px-3 py-2.5 text-[11px] text-emerald-800"><FileCheck2 class="size-4" />Semua file selesai diproses.</div>
            <article v-for="row in processRows" :key="row.item.documentId" class="space-y-2 rounded-xl border border-slate-200 p-3"><div class="flex items-start gap-2"><FileCheck2 class="mt-0.5 size-4 shrink-0 text-blue-600" /><div class="min-w-0 flex-1"><p class="break-words text-xs font-semibold text-slate-800">{{ row.item.fileName }}</p><p class="mt-1 text-[10px] text-slate-400">{{ row.versions?.[0]?.data?.processing?.pageCount ?? '—' }} halaman · {{ row.versions?.[0]?.data?.processing?.indexedCount ?? 0 }} chunk</p></div><StatusBadge :status="row.versions?.[0]?.status || row.item.status" /></div><p v-if="row.versions?.[0]?.status === 'FAILED' && row.versions?.[0]?.data?.processing?.error" class="break-words rounded-lg border border-red-200 bg-red-50 p-2.5 text-[10px] leading-5 text-red-800"><b>Alasan gagal:</b> {{ row.versions[0].data.processing.error }}</p><p v-if="row.versions?.[0]?.data?.processing?.manualReviewPages?.length" class="text-[10px] text-amber-700">Perlu diperiksa: halaman {{ row.versions[0].data.processing.manualReviewPages.join(', ') }}</p><p v-if="row.versions?.[0]?.data?.processing?.processedAt" class="text-[10px] text-slate-400">Selesai {{ formatDateTime(row.versions[0].data.processing.processedAt) }}</p><BaseButton v-if="row.versions?.[0]?.status === 'FAILED'" variant="secondary" size="sm" @click="retry(row.item.documentId)"><RotateCcw class="size-3.5" />Coba ulang</BaseButton></article>
          </div>
          <div v-if="uploadFailures.length" class="mt-4 space-y-2 rounded-xl border border-red-200 bg-red-50 p-3"><p class="text-xs font-semibold text-red-800">File gagal diunggah atau didaftarkan</p><p v-for="failure in uploadFailures" :key="failure.fileName" class="break-words text-[10px] leading-5 text-red-700"><b>{{ failure.fileName }}:</b> {{ failure.error }}</p></div>
        </PanelCard>
        <PanelCard title="Alur pemrosesan"><div class="space-y-4"><div v-for="(item, index) in ['Unggah file ke penyimpanan', 'Ekstraksi teks PDF per halaman', 'Chunking dan indexing dokumen acuan']" :key="item" class="flex gap-3"><span class="grid size-6 shrink-0 place-items-center rounded-full bg-blue-50 text-[10px] font-bold text-blue-700">{{ index + 1 }}</span><p class="pt-1 text-[11px] leading-5 text-slate-600">{{ item }}</p></div><div class="flex items-start gap-2 rounded-xl border border-slate-100 p-3 text-[10px] leading-5 text-slate-500"><FileImage class="mt-0.5 size-4 shrink-0 text-teal-600" />Nama dokumen acuan dibuat dari nama file tanpa ekstensi.</div></div></PanelCard>
      </div>
    </section>
  </div>
</template>
