<script lang="ts">
  import { draftGuard, markDraftSaved } from '../stores/draft';
  import { onMount } from 'svelte';
  import { GetTimetable, SaveTimetable } from '../../../wailsjs/go/main/App';
  import { verifyAndRun } from '../stores/auth';
  import { Save, Check } from 'lucide-svelte';

  let ready = false;
  const days = ['一', '二', '三', '四', '五'];
  const periods = 8;
  const periodLabels = ['第 1 節', '第 2 節', '第 3 節', '第 4 節', '午休', '第 5 節', '第 6 節', '第 7 節'];
  const todayCol = new Date().getDay() - 1; // 0..4 for Mon..Fri

  let timetable: string[][] = Array.from({ length: 5 }, () => Array(periods).fill(''));
  let saved = false;

  async function load() {
    const data = await GetTimetable();
    if (data) {
      for (let d = 0; d < 5; d++) {
        for (let p = 0; p < periods; p++) {
          timetable[d][p] = data[d]?.[p] || '';
        }
      }
      timetable = timetable;
    }
  }

  async function handleSave() {
    try {
      await verifyAndRun(async () => {
        await SaveTimetable(timetable);
      }, '儲存課表');
      markDraftSaved();
      saved = true;
      setTimeout(() => { saved = false; }, 2200);
    } catch (e: any) {
      if (e.message !== '驗證失敗或已取消') {
        alert('儲存失敗: ' + e.message);
      }
    }
  }

  onMount(() => {
    load()
      .then(() => { ready = true; })
      .catch((e) => alert('載入失敗，請重新開啟此頁：' + e));
  });
</script>

<div class="page" use:draftGuard={{ value: JSON.stringify(timetable), ready, save: handleSave }}>
  <div class="page-header-bar">
    <div class="page-title-group">
      <h2 class="page-title">課表設定</h2>
      <p class="page-subtitle">點擊表格即可編輯週一至週五的每節課程內容</p>
    </div>
    <div class="header-actions">
      {#if saved}
        <span class="save-ok"><Check size={15} /> 已儲存課表</span>
      {/if}
      <button class="btn-primary" on:click={handleSave}>
        <Save size={15} />
        儲存課表
      </button>
    </div>
  </div>

  <div class="card timetable-card">
    <div class="table-wrapper">
      <table class="timetable">
        <thead>
          <tr>
            <th class="period-col">節次</th>
            {#each days as day, d}
              <th class:today-th={d === todayCol}>
                <span>週{day}</span>
                {#if d === todayCol}
                  <span class="today-dot">今天</span>
                {/if}
              </th>
            {/each}
          </tr>
        </thead>
        <tbody>
          {#each Array(periods) as _, p}
            <tr class:lunch-row={p === 4}>
              <td class="period-col">
                <span class="period-pill" class:lunch-pill={p === 4}>{periodLabels[p]}</span>
              </td>
              {#each days as _, d}
                <td class="cell" class:today-cell={d === todayCol}>
                  <input
                    type="text"
                    bind:value={timetable[d][p]}
                    placeholder={p === 4 ? '午休' : '—'}
                    class="cell-input"
                  />
                </td>
              {/each}
            </tr>
          {/each}
        </tbody>
      </table>
    </div>
  </div>
</div>

<style>
  .header-actions {
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .timetable-card {
    padding: 16px;
  }

  .table-wrapper {
    overflow-x: auto;
  }

  .timetable {
    width: 100%;
    border-collapse: separate;
    border-spacing: 0;
  }

  .timetable th {
    text-align: center;
    padding: 12px 8px;
    font-size: 13px;
    font-weight: 700;
    color: var(--text-secondary);
    background: var(--bg-subtle);
    border-bottom: 1px solid var(--border);
  }

  .timetable th.today-th {
    color: var(--accent);
    background: var(--accent-soft);
  }

  .today-dot {
    display: inline-block;
    margin-left: 5px;
    font-size: 10.5px;
    font-weight: 700;
    background: var(--accent);
    color: #ffffff;
    padding: 1px 7px;
    border-radius: 999px;
    vertical-align: middle;
  }

  .period-col {
    width: 82px;
    text-align: center !important;
    padding: 6px 8px;
  }

  .period-pill {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 4px 10px;
    border-radius: 8px;
    background: var(--bg-muted);
    color: var(--text-secondary);
    font-size: 12px;
    font-weight: 600;
    white-space: nowrap;
  }

  .period-pill.lunch-pill {
    background: var(--warning-soft);
    color: #b45309;
    border: 1px solid var(--warning-border);
  }

  .timetable tbody tr:hover td {
    background: transparent;
  }

  .timetable tbody tr.lunch-row td {
    background: #fffdf7;
  }

  .cell {
    padding: 5px;
    border-bottom: 1px solid #f0ede6;
  }

  .cell.today-cell {
    background: rgba(15, 118, 110, 0.03);
  }

  .cell-input {
    width: 100%;
    text-align: center;
    padding: 10px 6px;
    border: 1px solid transparent;
    border-radius: 9px;
    font-size: 14px;
    font-weight: 500;
    background: var(--bg-subtle);
    color: var(--text-primary);
  }

  .lunch-row .cell-input {
    background: #fef9ec;
  }

  .cell-input:hover {
    border-color: var(--border-strong);
    background: var(--bg-secondary);
  }

  .cell-input:focus {
    border-color: var(--accent);
    background: var(--bg-secondary);
    box-shadow: 0 0 0 3px rgba(15, 118, 110, 0.12);
  }
</style>
