<script lang="ts">
  import { onMount } from 'svelte';
  import { GetHolidays, AddHoliday, DeleteHoliday, ClearHolidays, SyncHolidays, ReportError } from '../../../wailsjs/go/main/App';
  import { verifyAndRun } from '../stores/auth';
  import { RefreshCw, X, CalendarPlus, Trash2, CalendarOff } from 'lucide-svelte';

  const weekdayLabels = ['日', '一', '二', '三', '四', '五', '六'];

  let holidays: string[] = [];
  let newDate = '';
  let syncing = false;

  function formatHoliday(dateStr: string): { display: string; weekday: string } {
    const parts = dateStr.split('-').map(Number);
    if (parts.length !== 3 || parts.some(isNaN)) {
      return { display: dateStr, weekday: '' };
    }
    const d = new Date(parts[0], parts[1] - 1, parts[2]);
    const wd = weekdayLabels[d.getDay()] || '';
    return {
      display: `${parts[0]}/${String(parts[1]).padStart(2, '0')}/${String(parts[2]).padStart(2, '0')}`,
      weekday: wd ? `週${wd}` : ''
    };
  }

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
  <div class="page-header-bar">
    <div class="page-title-group">
      <h2 class="page-title">假期管理</h2>
      <p class="page-subtitle">設定國定假日與彈性停課日，值日與抬餐排程將自動順延跳過</p>
    </div>
    <span class="badge badge-accent">已設定 {holidays.length} 天</span>
  </div>

  <div class="card toolbar-card">
    <div class="add-date-group">
      <input type="date" bind:value={newDate} class="date-input" />
      <button class="btn-primary" on:click={handleAdd} disabled={!newDate}>
        <CalendarPlus size={15} />
        新增假期
      </button>
    </div>

    <div class="right-actions">
      <button class="btn-secondary" on:click={handleSync} disabled={syncing}>
        <span class:spinning={syncing} class="icon-wrap"><RefreshCw size={14} /></span>
        {syncing ? '同步中…' : '同步政府行事曆'}
      </button>
      {#if holidays.length > 0}
        <button class="btn-danger-soft" on:click={handleClear}>
          <Trash2 size={14} />
          清空全部
        </button>
      {/if}
    </div>
  </div>

  <div class="card list-card">
    {#if holidays.length === 0}
      <div class="empty-state">
        <CalendarOff size={40} strokeWidth={1.5} />
        <p>目前尚未設定任何非週末假期</p>
      </div>
    {:else}
      <div class="holiday-grid">
        {#each holidays as h}
          {@const fmt = formatHoliday(h)}
          <div class="holiday-chip">
            <span class="holiday-date">{fmt.display}</span>
            {#if fmt.weekday}
              <span class="holiday-wd">{fmt.weekday}</span>
            {/if}
            <button class="chip-del" title="移除假期" on:click={() => handleDelete(h)}>
              <X size={13} />
            </button>
          </div>
        {/each}
      </div>
    {/if}
  </div>
</div>

<style>
  .toolbar-card {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    padding: 14px 16px;
    flex-wrap: wrap;
  }

  .add-date-group,
  .right-actions {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
  }

  .date-input {
    width: 170px;
  }

  .icon-wrap {
    display: inline-flex;
  }

  .spinning {
    animation: spin 1s linear infinite;
  }

  @keyframes spin {
    to { transform: rotate(360deg); }
  }

  .list-card {
    margin-top: 16px;
  }

  .holiday-grid {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
  }

  .holiday-chip {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: var(--bg-subtle);
    border: 1px solid var(--border);
    padding: 7px 10px 7px 14px;
    border-radius: 10px;
    transition: border-color 0.15s, background 0.15s;
  }

  .holiday-chip:hover {
    border-color: var(--border-strong);
    background: var(--bg-secondary);
  }

  .holiday-date {
    font-size: 13.5px;
    font-weight: 600;
    font-variant-numeric: tabular-nums;
    color: var(--text-primary);
  }

  .holiday-wd {
    font-size: 11px;
    font-weight: 600;
    color: var(--accent);
    background: var(--accent-soft);
    padding: 1px 7px;
    border-radius: 999px;
  }

  .chip-del {
    padding: 4px;
    border-radius: 6px;
    background: transparent;
    color: var(--text-tertiary);
  }

  .chip-del:hover {
    background: var(--danger-soft);
    color: var(--danger);
  }
</style>
