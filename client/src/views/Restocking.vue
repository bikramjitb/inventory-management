<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Set a budget and review recommendations based on items below their reorder point.</p>
    </div>

    <div v-if="loading" class="loading">Loading restocking data...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>

      <!-- Success Banner -->
      <div v-if="orderSuccess" class="success-banner">
        <div class="success-banner-content">
          <div class="success-banner-title">Order placed successfully</div>
          <div class="success-banner-body">
            Order <strong>{{ orderNumber }}</strong> has been submitted for fulfillment.
            <router-link to="/orders" class="success-link">View in Orders tab</router-link>
          </div>
        </div>
      </div>

      <!-- Budget Slider Card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Restocking Budget</h3>
          <span class="budget-display">{{ formatCurrency(budget) }}</span>
        </div>
        <div class="slider-section">
          <div class="slider-labels">
            <span>$0</span>
            <span>$500,000</span>
          </div>
          <input
            type="range"
            min="0"
            max="500000"
            step="5000"
            v-model.number="budget"
            class="budget-slider"
          />
          <div class="slider-ticks">
            <span>$0</span>
            <span>$125K</span>
            <span>$250K</span>
            <span>$375K</span>
            <span>$500K</span>
          </div>
        </div>
      </div>

      <!-- Budget Summary Bar -->
      <div class="card budget-summary-card">
        <div class="budget-summary-row">
          <div class="budget-summary-labels">
            <span class="budget-used-label">Budget Used</span>
            <span class="budget-total-label">{{ formatCurrency(budgetUsed) }} of {{ formatCurrency(budget) }}</span>
          </div>
          <div class="budget-meta">
            <span class="budget-item-count">{{ selectedItems.length }} item<span v-if="selectedItems.length !== 1">s</span> selected</span>
            <span v-if="overBudgetItems.length > 0" class="budget-overflow-count">{{ overBudgetItems.length }} over budget</span>
          </div>
        </div>
        <div class="budget-bar-track">
          <div
            class="budget-bar-fill"
            :class="budgetBarClass"
            :style="{ width: budgetBarWidth }"
          ></div>
        </div>
        <div class="budget-remaining">
          <span v-if="budget > 0">
            <strong>{{ formatCurrency(budgetRemaining) }}</strong> remaining
          </span>
          <span v-else class="muted">Set a budget to see recommendations.</span>
        </div>
      </div>

      <!-- Recommendations Table -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Restocking Recommendations</h3>
          <div class="card-header-actions">
            <span v-if="budget === 0" class="muted-label">Set a budget above to enable selections</span>
            <button
              v-else
              class="place-order-btn"
              :disabled="selectedItems.length === 0 || orderSuccess || orderSubmitting"
              @click="placeOrder"
            >
              <span v-if="orderSubmitting">Submitting...</span>
              <span v-else-if="orderSuccess">Order Placed</span>
              <span v-else>Place Order</span>
            </button>
          </div>
        </div>

        <!-- Order error -->
        <div v-if="orderError" class="order-error">{{ orderError }}</div>

        <!-- Empty state: budget is zero -->
        <div v-if="budget === 0" class="empty-state">
          <div class="empty-state-title">No budget set</div>
          <div class="empty-state-body">Adjust the budget slider above to generate restocking recommendations.</div>
        </div>

        <!-- Empty state: no low-stock items -->
        <div v-else-if="rankedItems.length === 0" class="empty-state">
          <div class="empty-state-title">All items adequately stocked</div>
          <div class="empty-state-body">No items are currently below their reorder point.</div>
        </div>

        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>Item Name</th>
                <th>SKU</th>
                <th>Category</th>
                <th>Trend</th>
                <th class="num-col">Current Stock</th>
                <th class="num-col">Reorder Point</th>
                <th class="num-col">Shortage</th>
                <th class="num-col">Units to Order</th>
                <th class="num-col">Unit Cost</th>
                <th class="num-col">Line Total</th>
                <th>Status</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in rankedItems"
                :key="item.sku"
                :class="{ 'row-over-budget': !item.included }"
              >
                <td class="item-name-cell">{{ item.name }}</td>
                <td><code class="sku-code">{{ item.sku }}</code></td>
                <td class="category-cell">{{ item.category }}</td>
                <td>
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
                <td class="num-col">{{ item.current_stock.toLocaleString() }}</td>
                <td class="num-col">{{ item.reorder_point.toLocaleString() }}</td>
                <td class="num-col shortage-col">{{ item.shortage.toLocaleString() }}</td>
                <td class="num-col">
                  <span :class="{ 'muted': !item.included }">{{ item.quantity_to_order.toLocaleString() }}</span>
                </td>
                <td class="num-col">{{ formatCurrency(item.unit_cost) }}</td>
                <td class="num-col">
                  <span :class="{ 'muted': !item.included }">{{ formatCurrency(item.line_total) }}</span>
                </td>
                <td>
                  <span v-if="item.included" class="badge success">In order</span>
                  <span v-else class="badge over-budget-badge">Over budget</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const loading = ref(true)
    const error = ref(null)
    const budget = ref(100000)

    const demandForecasts = ref([])
    const inventoryItems = ref([])

    // Order state
    const orderSubmitting = ref(false)
    const orderSuccess = ref(false)
    const orderError = ref(null)
    const orderNumber = ref(null)

    // Filter inventory to low-stock items, enrich with trend from forecasts, sort by shortage desc
    const rankedItems = computed(() => {
      if (budget.value === 0) return []

      // Build a forecast lookup by item_sku for trend data
      const forecastBySku = {}
      for (const forecast of demandForecasts.value) {
        forecastBySku[forecast.item_sku] = forecast
      }

      // Find items below their reorder point
      const lowStock = []
      for (const inv of inventoryItems.value) {
        const qty = inv.quantity_on_hand ?? 0
        const reorderPt = inv.reorder_point ?? 0

        if (qty >= reorderPt) continue

        const shortage = reorderPt - qty
        const quantity_to_order = shortage
        const unit_cost = inv.unit_cost || 0
        const line_total = quantity_to_order * unit_cost

        const forecast = forecastBySku[inv.sku]
        const trend = forecast ? forecast.trend : 'stable'

        lowStock.push({
          sku: inv.sku,
          name: inv.name,
          category: inv.category || '',
          trend,
          current_stock: qty,
          reorder_point: reorderPt,
          shortage,
          quantity_to_order,
          unit_cost,
          line_total,
          included: false // will be set by greedy selection below
        })
      }

      // Sort by shortage descending (biggest shortage = highest priority)
      lowStock.sort((a, b) => b.shortage - a.shortage)

      // Greedy selection within budget
      let cumulative = 0
      for (const item of lowStock) {
        if (cumulative + item.line_total <= budget.value) {
          item.included = true
          cumulative += item.line_total
        } else {
          item.included = false
        }
      }

      return lowStock
    })

    const selectedItems = computed(() => rankedItems.value.filter(i => i.included))
    const overBudgetItems = computed(() => rankedItems.value.filter(i => !i.included))

    const budgetUsed = computed(() => selectedItems.value.reduce((sum, i) => sum + i.line_total, 0))
    const budgetRemaining = computed(() => Math.max(0, budget.value - budgetUsed.value))

    const budgetBarWidth = computed(() => {
      if (budget.value === 0) return '0%'
      const pct = Math.min(100, (budgetUsed.value / budget.value) * 100)
      return pct.toFixed(1) + '%'
    })

    const budgetBarClass = computed(() => {
      if (budget.value === 0) return ''
      const pct = (budgetUsed.value / budget.value) * 100
      if (pct >= 95) return 'bar-danger'
      if (pct >= 75) return 'bar-warning'
      return 'bar-success'
    })

    const formatCurrency = (value) => {
      if (value == null) return '$0'
      return value.toLocaleString('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 })
    }

    const loadData = async () => {
      loading.value = true
      error.value = null
      try {
        const [inventory, forecasts] = await Promise.all([
          api.getInventory(),
          api.getDemandForecasts()
        ])
        inventoryItems.value = inventory
        demandForecasts.value = forecasts
      } catch (err) {
        error.value = 'Failed to load restocking data: ' + (err.message || 'Unknown error')
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      if (selectedItems.value.length === 0) return
      orderSubmitting.value = true
      orderError.value = null

      const payload = {
        items: selectedItems.value.map(i => ({
          sku: i.sku,
          name: i.name,
          quantity: i.quantity_to_order,
          unit_price: i.unit_cost
        })),
        total_value: budgetUsed.value,
        warehouse: null
      }

      try {
        const response = await api.submitRestockingOrder(payload)
        orderSuccess.value = true
        orderNumber.value = response.order_number || response.id || 'RST-' + Date.now()
      } catch (err) {
        orderError.value = 'Failed to submit order: ' + (err.response?.data?.detail || err.message || 'Unknown error')
        console.error(err)
      } finally {
        orderSubmitting.value = false
      }
    }

    onMounted(loadData)

    return {
      loading,
      error,
      budget,
      rankedItems,
      selectedItems,
      overBudgetItems,
      budgetUsed,
      budgetRemaining,
      budgetBarWidth,
      budgetBarClass,
      formatCurrency,
      orderSubmitting,
      orderSuccess,
      orderError,
      orderNumber,
      placeOrder
    }
  }
}
</script>

<style scoped>
/* ---- Layout ---- */
.restocking {
  padding-bottom: 3rem;
}

/* ---- Success Banner ---- */
.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  border-radius: 10px;
  padding: 1rem 1.25rem;
  margin-bottom: 1.25rem;
}

.success-banner-title {
  font-size: 0.938rem;
  font-weight: 700;
  color: #065f46;
  margin-bottom: 0.25rem;
}

.success-banner-body {
  font-size: 0.875rem;
  color: #065f46;
}

.success-link {
  margin-left: 1rem;
  color: #2563eb;
  font-weight: 600;
  text-decoration: none;
}

.success-link:hover {
  text-decoration: underline;
}

/* ---- Budget Slider ---- */
.slider-section {
  padding: 0.5rem 0 0.25rem;
}

.slider-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #94a3b8;
  margin-bottom: 0.5rem;
}

.budget-slider {
  width: 100%;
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
  border-radius: 50%;
  background: #2563eb;
  border: 2px solid white;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.2);
  cursor: pointer;
  transition: box-shadow 0.2s;
}

.budget-slider::-webkit-slider-thumb:hover {
  box-shadow: 0 0 0 4px rgba(37, 99, 235, 0.15);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  border: 2px solid white;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.2);
  cursor: pointer;
}

.slider-ticks {
  display: flex;
  justify-content: space-between;
  margin-top: 0.5rem;
  font-size: 0.75rem;
  color: #94a3b8;
}

.budget-display {
  font-size: 1.375rem;
  font-weight: 700;
  color: #2563eb;
  letter-spacing: -0.025em;
}

/* ---- Budget Summary Bar ---- */
.budget-summary-card {
  padding-bottom: 1rem;
}

.budget-summary-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 0.625rem;
}

.budget-summary-labels {
  display: flex;
  flex-direction: column;
  gap: 0.125rem;
}

.budget-used-label {
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: #64748b;
}

.budget-total-label {
  font-size: 1rem;
  font-weight: 700;
  color: #0f172a;
}

.budget-meta {
  display: flex;
  gap: 1rem;
  align-items: center;
}

.budget-item-count {
  font-size: 0.875rem;
  color: #475569;
}

.budget-overflow-count {
  font-size: 0.813rem;
  color: #dc2626;
  font-weight: 600;
}

.budget-bar-track {
  width: 100%;
  height: 10px;
  background: #f1f5f9;
  border-radius: 5px;
  overflow: hidden;
  border: 1px solid #e2e8f0;
}

.budget-bar-fill {
  height: 100%;
  border-radius: 5px;
  transition: width 0.3s ease, background-color 0.3s ease;
}

.budget-bar-fill.bar-success {
  background: #10b981;
}

.budget-bar-fill.bar-warning {
  background: #f59e0b;
}

.budget-bar-fill.bar-danger {
  background: #ef4444;
}

.budget-remaining {
  margin-top: 0.5rem;
  font-size: 0.875rem;
  color: #475569;
}

.muted {
  color: #94a3b8;
}

/* ---- Card Header Actions ---- */
.card-header-actions {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.muted-label {
  font-size: 0.875rem;
  color: #94a3b8;
  font-style: italic;
}

.place-order-btn {
  padding: 0.5rem 1.25rem;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s, opacity 0.2s;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* ---- Order Error ---- */
.order-error {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
  padding: 0.75rem 1rem;
  border-radius: 6px;
  margin-bottom: 1rem;
  font-size: 0.875rem;
}

/* ---- Empty State ---- */
.empty-state {
  padding: 3rem 2rem;
  text-align: center;
}

.empty-state-title {
  font-size: 1.125rem;
  font-weight: 600;
  color: #334155;
  margin-bottom: 0.5rem;
}

.empty-state-body {
  font-size: 0.875rem;
  color: #64748b;
}

/* ---- Table ---- */
.num-col {
  text-align: right;
}

.item-name-cell {
  font-weight: 500;
  color: #0f172a;
  max-width: 200px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.category-cell {
  font-size: 0.875rem;
  color: #475569;
}

.sku-code {
  font-family: 'SFMono-Regular', Consolas, monospace;
  font-size: 0.813rem;
  background: #f1f5f9;
  padding: 0.125rem 0.375rem;
  border-radius: 4px;
  color: #475569;
}

.shortage-col {
  font-weight: 600;
  color: #dc2626;
}

/* Over-budget row */
.row-over-budget td {
  color: #94a3b8;
}

.row-over-budget .item-name-cell {
  color: #94a3b8;
  font-weight: 400;
}

.row-over-budget .sku-code {
  color: #cbd5e1;
  background: #f8fafc;
}

.row-over-budget .shortage-col {
  color: #94a3b8;
  font-weight: 400;
}

.over-budget-badge {
  background: #f1f5f9;
  color: #94a3b8;
  display: inline-block;
  padding: 0.313rem 0.75rem;
  border-radius: 6px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}
</style>
