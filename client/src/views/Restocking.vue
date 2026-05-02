<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Budget control + summary -->
      <div class="budget-section">
        <div class="budget-control card">
          <div class="card-header">
            <h3 class="card-title">{{ t('restocking.budgetLabel') }}</h3>
          </div>
          <div class="budget-slider-row">
            <span class="budget-min">{{ currencySymbol }}0</span>
            <input
              type="range"
              v-model.number="budget"
              min="0"
              max="15000"
              step="250"
              class="budget-slider"
            />
            <span class="budget-max">{{ currencySymbol }}15,000</span>
          </div>
          <div class="budget-value">{{ currencySymbol }}{{ budget.toLocaleString() }}</div>
        </div>

        <div class="budget-summary card">
          <div class="card-header">
            <h3 class="card-title">{{ t('restocking.budgetUsed') }}</h3>
          </div>
          <div class="summary-stats">
            <div class="summary-stat">
              <span class="summary-label">{{ t('restocking.totalCost') }}</span>
              <span class="summary-value cost">{{ currencySymbol }}{{ totalCost.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</span>
            </div>
            <div class="summary-stat">
              <span class="summary-label">{{ t('restocking.remaining') }}</span>
              <span class="summary-value remaining">{{ currencySymbol }}{{ remaining.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</span>
            </div>
            <div class="summary-stat">
              <span class="summary-label">{{ t('restocking.recommendedItems') }}</span>
              <span class="summary-value">{{ recommendedItems.length }}</span>
            </div>
          </div>
          <div class="budget-bar">
            <div class="budget-bar-fill" :style="{ width: budgetUsedPercent + '%' }"></div>
          </div>
        </div>
      </div>

      <!-- Recommended items table -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.recommendedItems') }} ({{ recommendedItems.length }})</h3>
        </div>

        <div v-if="recommendedItems.length === 0" class="empty-state">
          {{ t('restocking.noItems') }}
        </div>
        <div v-else class="table-container">
          <table class="restocking-table">
            <thead>
              <tr>
                <th>{{ t('restocking.sku') }}</th>
                <th>{{ t('restocking.itemName') }}</th>
                <th>{{ t('restocking.trend') }}</th>
                <th class="col-num">{{ t('restocking.orderQty') }}</th>
                <th class="col-num">{{ t('restocking.unitCost') }}</th>
                <th class="col-num">{{ t('restocking.lineTotal') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendedItems" :key="item.id">
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ item.item_name }}</td>
                <td>
                  <span :class="['badge', item.trend]">
                    {{ trendIcon(item.trend) }} {{ t(`trends.${item.trend}`) }}
                  </span>
                </td>
                <td class="col-num">{{ item.orderQty }}</td>
                <td class="col-num">{{ currencySymbol }}{{ item.unit_cost.toFixed(2) }}</td>
                <td class="col-num"><strong>{{ currencySymbol }}{{ item.lineTotal.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</strong></td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="place-order-row">
          <span v-if="submitError" class="order-error">{{ submitError }}</span>
          <span v-if="orderPlaced" class="order-success">{{ t('restocking.orderPlaced') }}</span>
          <button
            class="btn-place-order"
            :disabled="recommendedItems.length === 0 || orderPlaced"
            @click="placeOrder"
          >
            {{ t('restocking.placeOrder') }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted, watch } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { t, currentCurrency } = useI18n()
    const loading = ref(true)
    const error = ref(null)
    const forecasts = ref([])
    const budget = ref(5000)
    const orderPlaced = ref(false)
    const submitError = ref(null)

    const currencySymbol = computed(() => currentCurrency.value === 'JPY' ? '¥' : '$')

    const loadForecasts = async () => {
      try {
        loading.value = true
        forecasts.value = await api.getDemandForecasts()
      } catch (err) {
        error.value = 'Failed to load demand forecasts: ' + err.message
      } finally {
        loading.value = false
      }
    }

    // Greedy algorithm: tier by trend, then largest gap first, fill within budget
    const recommendedItems = computed(() => {
      const TREND_TIER = { increasing: 1, stable: 2, decreasing: 3 }

      const candidates = forecasts.value
        .filter(f => f.forecasted_demand > f.current_demand)
        .map(f => ({
          ...f,
          orderQty: f.forecasted_demand - f.current_demand,
          lineTotal: (f.forecasted_demand - f.current_demand) * f.unit_cost,
          tier: TREND_TIER[f.trend] ?? 3
        }))
        .sort((a, b) => a.tier - b.tier || b.orderQty - a.orderQty)

      let spent = 0
      const selected = []
      for (const item of candidates) {
        if (spent + item.lineTotal <= budget.value) {
          selected.push(item)
          spent += item.lineTotal
        }
      }
      return selected
    })

    const totalCost = computed(() => recommendedItems.value.reduce((sum, i) => sum + i.lineTotal, 0))
    const remaining = computed(() => budget.value - totalCost.value)
    const budgetUsedPercent = computed(() => budget.value > 0 ? Math.min(100, (totalCost.value / budget.value) * 100) : 0)

    // Reset order-placed state when budget changes
    watch(budget, () => {
      orderPlaced.value = false
      submitError.value = null
    })

    const trendIcon = (trend) => {
      if (trend === 'increasing') return '↑'
      if (trend === 'decreasing') return '↓'
      return '→'
    }

    const placeOrder = async () => {
      try {
        const items = recommendedItems.value.map(i => ({
          sku: i.item_sku,
          name: i.item_name,
          quantity: i.orderQty,
          unit_cost: i.unit_cost
        }))
        await api.createRestockingOrder({ items, total_cost: totalCost.value })
        orderPlaced.value = true
      } catch (err) {
        submitError.value = 'Failed to place order: ' + err.message
      }
    }

    onMounted(loadForecasts)

    return {
      t,
      loading,
      error,
      budget,
      currencySymbol,
      recommendedItems,
      totalCost,
      remaining,
      budgetUsedPercent,
      orderPlaced,
      submitError,
      trendIcon,
      placeOrder
    }
  }
}
</script>

<style scoped>
.budget-section {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
  margin-bottom: 1.5rem;
}

.budget-slider-row {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem 0 0.5rem;
}

.budget-slider {
  flex: 1;
  height: 6px;
  -webkit-appearance: none;
  appearance: none;
  background: #e2e8f0;
  border-radius: 3px;
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  background: #2563eb;
  border-radius: 50%;
  cursor: pointer;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  background: #2563eb;
  border-radius: 50%;
  cursor: pointer;
  border: none;
}

.budget-min,
.budget-max {
  font-size: 0.8rem;
  color: #64748b;
  white-space: nowrap;
}

.budget-value {
  font-size: 2rem;
  font-weight: 700;
  color: #0f172a;
  padding: 0.5rem 0;
}

.summary-stats {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  padding: 0.5rem 0 1rem;
}

.summary-stat {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.summary-label {
  font-size: 0.875rem;
  color: #64748b;
}

.summary-value {
  font-size: 0.95rem;
  font-weight: 700;
  color: #0f172a;
}

.summary-value.cost { color: #0f172a; }
.summary-value.remaining { color: #059669; }

.budget-bar {
  height: 8px;
  background: #f1f5f9;
  border-radius: 4px;
  overflow: hidden;
  margin-top: 0.25rem;
}

.budget-bar-fill {
  height: 100%;
  background: linear-gradient(90deg, #2563eb, #3b82f6);
  border-radius: 4px;
  transition: width 0.3s ease;
}

.restocking-table {
  table-layout: fixed;
  width: 100%;
}

.col-num {
  text-align: right;
  width: 120px;
}

.empty-state {
  padding: 2.5rem;
  text-align: center;
  color: #64748b;
  font-size: 0.9rem;
}

.place-order-row {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 1rem;
  padding: 1.25rem 1.5rem;
  border-top: 1px solid #f1f5f9;
}

.order-success {
  font-size: 0.875rem;
  font-weight: 600;
  color: #059669;
}

.order-error {
  font-size: 0.875rem;
  font-weight: 600;
  color: #dc2626;
}

.btn-place-order {
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 8px;
  padding: 0.625rem 1.5rem;
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-place-order:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-place-order:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}
</style>
