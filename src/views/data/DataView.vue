<template>
  <div class="p-6 space-y-6 min-h-screen">
    <h1 class="text-2xl font-bold mt-10 sm:mt-2 text-gray-800">Data</h1>

    <!-- Filter Section -->
    <section class="bg-white p-6 rounded-lg shadow-md">
      <div class="mb-4">
        <div
          class="flex flex-col space-y-2 sm:flex-row sm:space-y-0 sm:space-x-4 mt-2"
        >
          <div class="flex flex-col space-y-2 sm:flex-row sm:space-x-4 sm:space-y-0 mt-2 sm:mt-0">
            <label class="inline-flex items-center">
              <input type="radio" value="2min" v-model="dataType" class="accent-blue-600" />
              <span class="ml-2">2 Menit</span>
            </label>
            <label class="inline-flex items-center">
              <input type="radio" value="hourly" v-model="dataType" class="accent-blue-600" />
              <span class="ml-2">Per Jam</span>
            </label>
            <label class="inline-flex items-center">
              <input type="radio" value="daily" v-model="dataType" class="accent-blue-600" />
              <span class="ml-2">Per Hari</span>
            </label>
          </div>
        </div>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-6 gap-4">
        <div>
          <label class="text-sm text-gray-600">Mulai</label>
          <input
            type="date"
            v-model="startDate"
            class="form-input w-full mt-1 border p-2 rounded-md"
          />
        </div>
        <div>
          <label class="text-sm text-gray-600">Hingga</label>
          <input
            type="date"
            v-model="endDate"
            class="form-input w-full mt-1 border p-2 rounded-md"
          />
        </div>

        <div class="flex items-end sm:col-span-2 md:col-span-1">
          <button
            @click="fetchData"
            class="bg-blue-700 text-white px-4 py-2 rounded hover:bg-blue-800 w-full flex items-center justify-center"
          >
            Filter
          </button>
        </div>
      </div>
    </section>

    <!-- Grafik Section -->
    <button
      @click="showChart = !showChart"
      class="bg-blue-500 text-white px-3 py-1 rounded w-full sm:w-auto"
    >
      Show Chart
    </button>

    <!-- Grafik Section -->
    <section v-if="showChart" class="bg-white p-4 sm:p-6 rounded-lg shadow-md">
      <div class="text-gray-600 mb-4">Grafik Report:</div>

      <!-- Filter tanggal -->
      <div class="flex flex-col sm:flex-row gap-4 mb-4">
        <div class="flex-1">
          <label class="text-sm text-gray-600">Mulai</label>
          <input
            type="date"
            v-model="chartStartDate"
            class="form-input w-full mt-1 border p-2 rounded-md"
          />
        </div>
        <div class="flex-1">
          <label class="text-sm text-gray-600">Hingga</label>
          <input
            type="date"
            v-model="chartEndDate"
            class="form-input w-full mt-1 border p-2 rounded-md"
          />
        </div>
        <!-- Tombol load -->
        <div class="flex items-end">
          <button
            @click="fetchChartData"
            class="bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600 w-full sm:w-auto"
          >
            Load Chart
          </button>
        </div>
      </div>

      <!-- Pilihan parameter -->
      <div class="mb-4">
        <label class="font-semibold text-gray-700">Pilih Parameter:</label>
        <div class="flex flex-wrap gap-3 mt-2">
          <label
            v-for="param in Object.keys(chartData[0] || {}).filter(
              (k) => k !== 'waktu' && k !== 'stasiun',
            )"
            :key="param"
            class="inline-flex items-center text-sm sm:text-base"
          >
            <input
              type="checkbox"
              :value="param"
              v-model="selectedParams"
              class="accent-blue-600"
            />
            <span class="ml-2 capitalize">{{ param }}</span>
          </label>
        </div>
      </div>

      <!-- Tombol kontrol -->
      <div class="flex flex-col sm:flex-row gap-3 items-stretch sm:items-center mb-4">
        <button
          @click="selectAllParams"
          class="bg-blue-500 text-white px-3 py-2 rounded hover:bg-blue-600 w-full sm:w-auto"
        >
          Tampilkan Semua
        </button>
        <button
          @click="clearParams"
          class="bg-gray-400 text-white px-3 py-2 rounded hover:bg-gray-500 w-full sm:w-auto"
        >
          Hapus Semua
        </button>
      </div>

      <!-- Chart -->
      <div class="w-full border border-dashed text-gray-400 rounded-lg overflow-x-auto">
        <ApexCharts
          type="line"
          height="350"
          width="100%"
          :options="chartOptions"
          :series="chartSeries"
        />
      </div>
    </section>

    <!-- Tabel -->
    <section
      class="bg-white p-4 sm:p-6 rounded-lg sm:rounded-2xl shadow-lg w-full lg:w-full lg:max-w-none"
    >
      <div class="mb-4">
        <label class="font-semibold text-gray-800 text-lg">Tampilkan Kolom:</label>
      </div>

      <!-- Export Buttons -->
      <div class="flex flex-wrap justify-end gap-2 mb-3">
        <button
          @click="downloadCurrentPage"
          class="px-3 py-2 bg-gray-600 text-white rounded hover:bg-blue-700 text-sm"
        >
          Download Current Page
        </button>
        <button
          @click="downloadAllPages"
          class="px-3 py-2 bg-gray-600 text-white rounded hover:bg-blue-700 text-sm"
        >
          Download All
        </button>
      </div>

      <div class="w-full overflow-x-auto rounded-xl border border-gray-200 shadow-sm min-h-[200px]">
        <!-- Loading State -->
        <div v-if="loadingTable" class="flex flex-col items-center justify-center py-10 w-full">
          <svg
            class="animate-spin h-10 w-10 text-blue-600 mb-2"
            xmlns="http://www.w3.org/2000/svg"
            fill="none"
            viewBox="0 0 24 24"
          >
            <circle
              class="opacity-25"
              cx="12"
              cy="12"
              r="10"
              stroke="currentColor"
              stroke-width="4"
            ></circle>
            <path
              class="opacity-75"
              fill="currentColor"
              d="M4 12a8 8 0 018-8v4a4 4 0 00-4 4H4z"
            ></path>
          </svg>
          <span class="text-gray-500">Memuat data...</span>
        </div>

        <!-- Table Content -->
        <table
          v-else-if="dataTable.length"
          class="table-auto min-w-[700px] w-full text-sm text-gray-700 border-collapse"
        >
          <thead class="bg-gradient-to-r from-blue-500 to-blue-600">
            <tr>
              <th class="px-3 py-2 border-b text-center font-semibold text-white whitespace-nowrap">
                Waktu
              </th>
              <th
                v-for="key in dynamicColumns"
                :key="key"
                class="px-3 py-2 border-b text-center font-semibold text-white whitespace-nowrap"
              >
                {{ key.replaceAll('_', ' ') }}
                <span v-if="columnUnits[key]" class="block text-xs font-normal text-blue-100">
                  ({{ columnUnits[key] }})
                </span>
              </th>
            </tr>
          </thead>
          <tbody>
            <tr
              v-for="(row, index) in dataTable"
              :key="index"
              class="even:bg-blue-100 hover:bg-blue-200 transition-colors"
            >
              <!-- Waktu -->
              <td class="px-3 py-2 border-b text-gray-600 text-center whitespace-normal sm:whitespace-nowrap">
                {{ row.waktu }}
              </td>

              <!-- Kolom sensor -->
              <td
                v-for="key in dynamicColumns"
                :key="key"
                class="px-3 py-2 border-b text-center whitespace-normal sm:whitespace-nowrap"
                :class="getColorClass(row[key], key)"
              >
                {{ row[key] ?? '-' }}
              </td>
            </tr>
          </tbody>
        </table>

        <!-- Empty State -->
        <div v-else class="py-10 w-full text-center text-gray-500">Tidak ada data ditemukan.</div>
      </div>
    </section>

    <!-- Pagination -->
    <div v-if="totalPages > 1" class="flex justify-center mt-4">
      <ul class="flex flex-wrap items-center gap-1 text-xs sm:text-sm">
        <!-- First Page -->
        <li>
          <button
            @click="changePage(1)"
            :disabled="currentPage === 1"
            class="px-2 py-1 border rounded disabled:opacity-50"
          >
            «
          </button>
        </li>

        <!-- Previous -->
        <li>
          <button
            @click="changePage(currentPage - 1)"
            :disabled="currentPage === 1"
            class="px-2 py-1 border rounded disabled:opacity-50"
          >
            ‹
          </button>
        </li>

        <!-- Page Numbers -->
        <li v-for="page in pageNumbersToShow" :key="page" class="hidden sm:inline-block">
          <button
            @click="changePage(page)"
            :class="[
              'px-3 py-1 rounded border',
              page === currentPage ? 'bg-blue-600 text-white' : 'bg-white hover:bg-gray-100',
            ]"
          >
            {{ page }}
          </button>
        </li>

        <!-- Next -->
        <li>
          <button
            @click="changePage(currentPage + 1)"
            :disabled="currentPage === totalPages"
            class="px-2 py-1 border rounded disabled:opacity-50"
          >
            ›
          </button>
        </li>

        <!-- Last Page -->
        <li>
          <button
            @click="changePage(totalPages)"
            :disabled="currentPage === totalPages"
            class="px-2 py-1 border rounded disabled:opacity-50"
          >
            »
          </button>
        </li>
      </ul>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from "vue"
import axios from "axios"
import { DateTime } from "luxon"
import * as XLSX from "xlsx"

// State
const dataTable = ref([])
const loadingTable = ref(false)
const currentPage = ref(1)
const totalPages = ref(1)
const perPage = 20
const startDate = ref("")
const endDate = ref("")
const dataType = ref("2min")
const showChart = ref(false)
const chartSeries = ref([])
const chartCategories = ref([])
const chartStartDate = ref(DateTime.now().toISODate())
const chartEndDate = ref(DateTime.now().toISODate())
const selectedParams = ref([''])
const chartData = ref([])
const thresholdsChart = {
  pm25: { min: 0, max: 65 },
  pm10: { min: 0, max: 150 },
  so2: { min: 0, max: 80 },
  no2: { min: 0, max: 200 },
  o3: { min: 0, max: 120 },
  co: { min: 0, max: 10000 },
  hc: { min: 0, max: 200 },
}

// Kolom dinamis
const dynamicColumns = ref(["pH", "cod", "tss", "nh3n", "debit"])
const columnUnits = {
  pH: "",
  cod: "mg/L",
  tss: "mg/L",
  nh3n: "mg/L",
  debit: "L/s",
}

// Fungsi ambil endpoint sesuai tipe data
const getEndpoint = () => {
  switch (dataType.value) {
    case "2min":
      return "http://localhost:3000/data/2menit"
    case "hourly":
      return "http://localhost:3000/data/hourly"
    case "daily":
      return "http://localhost:3000/data/daily"
    default:
      return "http://localhost:3000/data/2menit"
  }
}

// Ambil data tabel
const fetchData = async () => {
  if (!startDate.value || !endDate.value) {
    alert("Mohon isi tanggal mulai dan hingga.")
    return
  }

  const from = DateTime.fromISO(startDate.value).startOf("day").toISO()
  const to = DateTime.fromISO(endDate.value).endOf("day").toISO()

  loadingTable.value = true
  try {
    const res = await axios.post(getEndpoint(), {
      from_date: from,
      to_date: to,
      page: currentPage.value,
      per_page: perPage,
    })

    dataTable.value = res.data?.data || []
    totalPages.value = res.data?.total_pages || 1

    console.log("test",res.data);
    console.log("Fetched data:", dataTable.value);
  
    
    
  } catch (err) {
    console.error("Gagal fetch data:", err)
    dataTable.value = []
    totalPages.value = 1
  } finally {
    loadingTable.value = false
  }
}

// Ganti halaman
const changePage = (page) => {
  if (page >= 1 && page <= totalPages.value) {
    currentPage.value = page
    fetchData()
  }
}

// Pagination (maksimal 5 tombol)
const pageNumbersToShow = computed(() => {
  const range = []
  const start = Math.max(1, currentPage.value - 2)
  const end = Math.min(totalPages.value, currentPage.value + 2)
  for (let i = start; i <= end; i++) range.push(i)
  return range
})

// Export Excel
const exportToExcel = (rows, filename) => {
  const ws = XLSX.utils.json_to_sheet(rows)
  const wb = XLSX.utils.book_new()
  XLSX.utils.book_append_sheet(wb, ws, "Sheet1")
  XLSX.writeFile(wb, filename)
}

// Download hanya halaman sekarang
const downloadCurrentPage = () => {
  if (!dataTable.value.length) {
    alert("Tidak ada data untuk diunduh.")
    return
  }
  exportToExcel(dataTable.value, `sensor_${dataType.value}_page_${currentPage.value}.xlsx`)
}

// Download semua data (tanpa pagination)
const downloadAllPages = async () => {
  const from = DateTime.fromISO(startDate.value).startOf("day").toISO()
  const to = DateTime.fromISO(endDate.value).endOf("day").toISO()

  try {
    const res = await axios.post(getEndpoint(), {
      from_date: from,
      to_date: to,
      page: 1,
      per_page: 99999, // ambil semua
    })

    if (res.data?.data?.length) {
      exportToExcel(res.data.data, `sensor_${dataType.value}_all.xlsx`)
    } else {
      alert("Tidak ada data untuk diekspor.")
    }
  } catch (err) {
    console.error("Gagal download all:", err)
  }
}

// Warna sel sesuai kondisi
const getColorClass = (value, key) => {
  if (value == null) return ""
  if (key === "pH") {
    if (value < 6.5 || value > 8.5) return "bg-red-100 text-red-600 font-semibold"
  }
  return ""
}


const fetchChartData = async () => {
  if (!chartStartDate.value || !chartEndDate.value) {
    alert("Mohon isi tanggal mulai dan hingga untuk chart.")
    return
  }

  const start = DateTime.fromISO(chartStartDate.value).startOf("day")
  const end = DateTime.fromISO(chartEndDate.value).endOf("day")

  // hitung selisih hari
  const diff = end.startOf("day").diff(start.startOf("day"), "days").days
  if (diff !== 0) {
    alert("Rentang tanggal hanya boleh 1 hari!")
    return
  }

  const fromDate = start.toISO()
  const toDate = end.toISO()

  let endpoint = ""
  if (dataType.value === "2min") {
    endpoint = "http://localhost:3000/api/chart-data/2menit"
  } else if (dataType.value === "hourly") {
    endpoint = "http://localhost:3000/api/chart-data/hourly"
  } else if (dataType.value === "daily") {
    endpoint = "http://localhost:3000/api/chart-data/daily"
  }

  try {
    const response = await axios.post(endpoint, {
      from_date: fromDate,
      to_date: toDate,
      parameter: null,
    })

    chartData.value = response.data.data
  } catch (error) {
    console.error("Gagal ambil data chart:", error)
  }
}

const chartOptions = ref({
  chart: { type: 'line', height: 350, toolbar: { show: false }, zoom: { enabled: false } },
  stroke: { curve: 'smooth', width: 2 },
  xaxis: { categories: [], labels: { rotate: -45 } },
  yaxis: { title: { text: 'Nilai' } },
  legend: { position: 'top' },
  tooltip: { shared: true },
})

const transformToChart = () => {
  if (!chartData.value.length) return

  chartCategories.value = chartData.value.map((row) => row.waktu)

  let baseSeries = selectedParams.value.map((param) => ({
    name: param,
    data: chartData.value.map((row) => row[param] ?? null),
  }))

  // jika hanya 1 parameter → tambahkan batas atas & bawah
  if (selectedParams.value.length === 1) {
    const param = selectedParams.value[0]
    const thresholds = thresholdsChart[param]

    if (thresholds) {
      baseSeries.push({
        name: `Batas Atas (${thresholds.max})`, // langsung pakai angka max
        data: Array(chartCategories.value.length).fill(thresholds.max),
        stroke: { dashArray: 5, width: 2 },
        color: '#FF0000',
      })
      baseSeries.push({
        name: `Batas Bawah (${thresholds.min})`, // langsung pakai angka min
        data: Array(chartCategories.value.length).fill(thresholds.min),
        stroke: { dashArray: 5, width: 2 },
        color: '#00AAFF',
      })
    }
  }

  chartSeries.value = baseSeries

  chartOptions.value = {
    ...chartOptions.value,
    xaxis: { ...chartOptions.value.xaxis, categories: chartCategories.value },
  }
}

const selectAllParams = () => {
  if (chartData.value.length) {
    selectedParams.value = Object.keys(chartData.value[0]).filter(
      (k) => k !== 'waktu' && k !== 'stasiun',
    )
  }
}

const clearParams = () => {
  selectedParams.value = []
}

watch(chartData, () => {
  transformToChart()
})


// Load awal
onMounted(() => {
  const today = DateTime.now().toISODate()
  startDate.value = today
  endDate.value = today
  fetchData()
})
</script>

