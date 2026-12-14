<template>
  <div class="dashboard-data">
    <LoadingSpinner v-if="loading" />
    <div v-else>
      <div class="row sparkboxes mt-4 mb-4">
        <div class="col-12 col-md-4">
          <SummaryCard
            :value="totalInvestedAmountFormatted"
            label="Total Invested Amount"
            :icon="['fas', 'dollar-sign']"
          />
        </div>
        <div class="col-12 col-md-4">
          <SummaryCard
            :value="numberOfInvestments"
            label="Number of Investments"
            :icon="['fas', 'chart-line']"
          />
        </div>
        <div class="col-12 col-md-4">
          <SummaryCard
            :value="rateOfReturnFormatted"
            label="Rate of Return"
            :icon="['fas', 'sync-alt']"
          />
        </div>
      </div>
      <div class="row mt-5 mb-4">
        <div class="col-12 col-lg-6">
          <div class="chart-container">
            <BarChart :options="barChartOptions" :series="barChartData" />
          </div>
        </div>
        <div class="col-12 col-lg-6">
          <div class="chart-container">
            <PieChart :options="pieChartOptions" :series="pieChartData" />
          </div>
        </div>
      </div>
      <div class="row mt-4 mb-4">
        <div class="col-12 col-lg-6">
          <div class="chart-container">
            <TreemapChart :options="treemapOptions" :series="treemapSeries" />
          </div>
        </div>
        <div class="col-12 col-lg-6">
          <div class="chart-container">
            <LineChart :options="lineChartOptions" :series="lineChartData" />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import SummaryCard from '@/components/SummaryCard.vue';
import BarChart from '@/components/BarChart.vue';
import PieChart from '@/components/PieChart.vue';
import LineChart from '@/components/LineChart.vue';
import TreemapChart from '@/components/TreemapChart.vue';
import LoadingSpinner from '@/components/LoadingSpinner.vue';
import {
  calculateTotalInvestedAmount,
  calculateNumberOfInvestments,
  calculateRateOfReturn,
  accumulateBalancesByYear,
  balanceDistributionByType,
  balanceDistributionByCurrency,
  prepareTreemapData,
} from '@/utils.js';

export default {
  name: 'FinancialDashboardData',
  components: {
    SummaryCard,
    BarChart,
    PieChart,
    LineChart,
    TreemapChart,
    LoadingSpinner,
  },
  setup() {
    const totalInvestedAmount = ref(0);
    const numberOfInvestments = ref(0);
    const rateOfReturn = ref(0);
    const totalInvestedAmountFormatted = ref('');
    const rateOfReturnFormatted = ref('');
    const loading = ref(true);

    const lineChartOptions = ref({});
    const lineChartData = ref([]);
    const barChartOptions = ref({});
    const barChartData = ref([]);
    const pieChartOptions = ref({});
    const pieChartData = ref([]);
    const treemapOptions = ref({});
    const treemapSeries = ref([]);

    onMounted(async () => {
      try {
        const response = await axios.get('/api/positions');
        const positions = response.data;

        totalInvestedAmount.value = calculateTotalInvestedAmount(positions);
        numberOfInvestments.value = calculateNumberOfInvestments(positions);
        rateOfReturn.value = calculateRateOfReturn(positions);

        totalInvestedAmountFormatted.value =
          totalInvestedAmount.value.toLocaleString('en-US', {
            style: 'currency',
            currency: 'USD',
          });
        rateOfReturnFormatted.value = rateOfReturn.value.toFixed(2) + '%';

        const accumulatedBalances = accumulateBalancesByYear(positions);
        const lineChartCategories = Object.keys(accumulatedBalances).filter(
          (year) =>
            !isNaN(accumulatedBalances[year]) &&
            accumulatedBalances[year] !== null
        );
        const lineChartValues = lineChartCategories.map(
          (year) => accumulatedBalances[year]
        );
        lineChartData.value = [
          {
            name: 'Accumulated Balance',
            data: lineChartValues,
          },
        ];
        lineChartOptions.value = {
          chart: {
            type: 'line',
            foreColor: '#333',
            toolbar: { show: false },
          },
          xaxis: {
            categories: lineChartCategories,
          },
          yaxis: {
            labels: {
              formatter: function (value) {
                return value >= 1000000
                  ? `${(value / 1000000).toFixed(1)}M`
                  : `${(value / 1000).toFixed(1)}K`;
              },
            },
          },
          title: {
            text: 'Accumulated Balance Over Years',
            align: 'center',
          },
          dataLabels: {
            enabled: true,
            formatter: function (val) {
              return val >= 1000000
                ? `${(val / 1000000).toFixed(1)}M`
                : `${(val / 1000).toFixed(1)}K`;
            },
            style: {
              fontSize: '12px',
              colors: ['#304758'],
            },
          },
        };

        const typeBalances = balanceDistributionByType(positions);
        const barChartCategories = Object.keys(typeBalances);
        const barChartValues = Object.values(typeBalances);
        barChartData.value = [
          {
            name: 'Balance',
            data: barChartValues,
          },
        ];
        barChartOptions.value = {
          chart: {
            type: 'bar',
            foreColor: '#333',
          },
          xaxis: {
            categories: barChartCategories,
          },
          yaxis: {
            labels: {
              formatter: function (value) {
                return value >= 1000000
                  ? `${(value / 1000000).toFixed(1)}M`
                  : `${(value / 1000).toFixed(1)}K`;
              },
            },
          },
          dataLabels: {
            enabled: true,
            formatter: function (val) {
              return val >= 1000000
                ? `${(val / 1000000).toFixed(1)}M`
                : `${(val / 1000).toFixed(1)}K`;
            },
            style: {
              fontSize: '12px',
              colors: ['#304758'],
            },
          },
          title: {
            text: 'Balance Distribution by Investment Type',
            align: 'center',
          },
        };

        const currencyBalances = balanceDistributionByCurrency(positions);
        const pieChartSeries = Object.values(currencyBalances);
        const pieChartLabels = Object.keys(currencyBalances);

        pieChartData.value = pieChartSeries;
        pieChartOptions.value = {
          chart: {
            type: 'donut',
            foreColor: '#333',
          },
          labels: pieChartLabels,
          title: {
            text: 'Balance Distribution by Currency',
            align: 'center',
          },
          responsive: [
            {
              breakpoint: 480,
              options: {
                chart: {
                  width: 300,
                },
                legend: {
                  position: 'bottom',
                },
              },
            },
          ],
        };

        const treemapResult = prepareTreemapData(positions);
        treemapOptions.value = treemapResult.options;
        treemapSeries.value = treemapResult.series;
      } catch (error) {
        console.error('Error fetching positions:', error);
      } finally {
        loading.value = false;
      }
    });

    return {
      totalInvestedAmountFormatted,
      numberOfInvestments,
      rateOfReturnFormatted,
      lineChartOptions,
      lineChartData,
      barChartOptions,
      barChartData,
      pieChartOptions,
      pieChartData,
      treemapOptions,
      treemapSeries,
      loading,
    };
  },
};
</script>

<style scoped>
.dashboard-data { color:#333; max-width:1200px; margin:0 auto; padding:0 4px; width:100%; box-sizing:border-box; }
.chart-container { background:#fff; border-radius:10px; box-shadow:0 2px 4px rgba(0,0,0,.1); height:100%; width:100%; max-width:100%; min-width:0; overflow:hidden; padding:12px; box-sizing:border-box; margin-bottom:20px; }
.chart-container :deep(.apexcharts-canvas), .chart-container :deep(svg) { max-width:100% !important; }
.row > [class*="col-"] { min-width:0; }
@media (max-width:767px){ .dashboard-data{padding:0} .chart-container{padding:8px} }
</style>
