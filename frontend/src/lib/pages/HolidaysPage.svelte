<script lang="ts">
  import { onMount } from 'svelte';
  import { GetHolidays, AddHoliday, DeleteHoliday, ClearHolidays, SyncHolidays, ReportError } from '../../../wailsjs/go/main/App';
  import { verifyAndRun } from '../stores/auth';
  import { RefreshCw, X, Plus, Trash2 } from 'lucide-svelte';

  let holidays: string[] = [];
  let newDate = '';
  let syncing = false;

  async function loadHolidays() {
    holidays = (await GetHolidays()) || [];
    holidays.sort();
  }

  async function handleAdd() {
    if (!newDate) return;
    try {
      await verifyAndRun(async () => {
        await AddHoliday(newDate);
      }, '新增假期');
      newDate = '';
      await loadHolidays();
    } catch (e: any) {
      if (e.message !== '驗證失敗或已取消') {
        alert('新增失敗: ' + e.message);
      }
    }
  }

  async function handleDelete(dateStr: string) {
    if (!confirm(`確定刪除 ${dateStr} 假期？\n此日期將重新依工作日規則計算排程，此操作無法復原。`)) return;
    try {
      await verifyAndRun(async () => {
        await DeleteHoliday(dateStr);
      }, '刪除假期');
      await loadHolidays();
    } catch (e: any) {
      if (e.message !== '驗證失敗或已取消') {
        alert('刪除失敗: ' + e.message);
      }
    }
  }

  async function handleClear() {
    if (!confirm(`確定清空全部 ${holidays.length} 筆假期？\n這會影響值日與抬餐排程，此操作無法復原。`)) return;
    try {
      await verifyAndRun(async () => {
        await ClearHolidays();
      }, '清空假期');
      await loadHolidays();
    } catch (e: any) {
      if (e.message !== '驗證失敗或已取消') {
        alert('清空失敗: ' + e.message);
      }
    }
  }

  async function handleSync() {
    syncing = true;
    try {
      await verifyAndRun(async () => {
        const added = await SyncHolidays();
        await loadHolidays();
        alert(`同步完成，新增 ${added} 筆假期`);
      }, '同步政府假日');
    } catch (e: any) {
      if (e.message !== '驗證失敗或已取消') {
        ReportError(`假期同步失敗：${e?.message || e}`);
        alert('同步失敗: ' + e);
      }
    } finally {
      syncing = false;
    }
  }

  onMount(loadHolidays);
</script>

<div class="page">
  <div class="page-container">
    <div class="page-header-bar">
      <div class="page-title-group">
        <h2 class="page-title">假期管理</h2>
        <p class="page-subtitle">設定非週末國定假日或停課日，系統會自動跳過這些日期計算值日與複習考。</p>
      </div>
      <div class="header-actions">
        <span class="badge badge-muted">共 {holidays.length} 筆假期</span>
        <button class="btn-outline" on:click={handleSync} disabled={syncing}>
          <RefreshCw size={15} />
          {syncing ? '同步中…' : '同步政府假日'}
        </button>
        {#if holidays.length > 0}
          <button class="btn-danger" on:click={handleClear}>
            <Trash2 size={15} /> 清空全部
          </button>
        {/if}
      </div>
    </div>

    <div class="card">
      <div class="inline-form add-bar">
        <input type="date" bind:value={newDate} aria-label="新增假期日期" />
        <button class="btn-primary" on:click={handleAdd} disabled={!newDate}>
          <Plus size={15} /> 新增假期
        </button>
      </div>

      {#if holidays.length === 0}
        <div class="empty-state">尚無設定假期，可手動新增或點擊右上角「同步政府假日」自動匯入。</div>
      {:else}
        <div class="holiday-list">
          {#each holidays as h}
            <div class="holiday-item">
              <span class="holiday-date">{h}</span>
              <button
                class="btn-icon del-icon"
                aria-label={'刪除假期 ' + h}
                title="刪除"
                on:click={() => handleDelete(h)}
              >
                <X size={14} />
              </button>
            </div>
          {/each}
        </div>
      {/if}
    </div>
  </div>
</div>

<style>
  .header-actions {
    display: flex;
    align-items: center;
    gap: 10px;
    flex-wrap: wrap;
  }
  .add-bar {
    margin-bottom: 18px;
    max-width: 420px;
  }
  .holiday-list {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
  }
  .holiday-item {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 6px 8px 6px 14px;
    background: var(--bg-subtle);
    border: 1px solid var(--border);
    border-radius: 999px;
    font-weight: 600;
    font-variant-numeric: tabular-nums;
  }
  .del-icon {
    min-width: 26px;
    min-height: 26px;
    padding: 2px;
    border-radius: 50%;
  }
  .del-icon:hover {
    background: var(--danger-bg);
    color: var(--danger);
  }
</style>
