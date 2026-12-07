<script lang="ts">
  import { draftGuard, markDraftSaved } from '../stores/draft';
  import { onMount } from 'svelte';
  import { GetTimetable, SaveTimetable, GetSettings } from '../../../wailsjs/go/main/App';
  import { verifyAndRun } from '../stores/auth';
  import { Save, Check } from 'lucide-svelte';

  let ready = false;
  const days = ['一', '二', '三', '四', '五'];
  const periods = 8;
  const periodLabels = ['第 1 節', '第 2 節', '第 3 節', '第 4 節', '午休', '第 5 節', '第 6 節', '第 7 節'];
  const todayCol = new Date().getDay() - 1; // 0..4 for Mon..Fri

  let timetable: string[][] = Array.from({ length: 5 }, () => Array(periods).fill(''));
  let periodTimes: string[] = [];
  let saved = false;

  async function load() {
    const [data, settings] = await Promise.all([GetTimetable(), GetSettings().catch(() => null)]);
    periodTimes = settings?.period_times || [];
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
      setTimeout(() => {
        saved = false;
      }, 2200);
    } catch (e: any) {
      if (e.message !== '驗證失敗或已取消') {
        alert('儲存失敗: ' + e.message);
      }
    }
  }

  onMount(() => {
    load()
      .then(() => {
        ready = true;
      })
      .catch((e) => alert('載入失敗，請重新開啟此頁：' + e));
  });
</script>

<div class="page" use:draftGuard={{ value: JSON.stringify(timetable), ready, save: handleSave }}>
  <div class="page-container">
    <div class="page-header-bar">
      <div class="page-title-group">
        <h2 class="page-title">課表設定</h2>
        <p class="page-subtitle">點擊表格即可編輯週一至週五的每節課程內容，今日直欄會自動標記。</p>
      </div>
      <div class="header-actions">
        {#if saved}
          <span class="badge badge-success"><Check size={14} /> 已儲存課表</span>
        {/if}
        <button class="btn-primary" on:click={handleSave}>
          <Save size={15} /> 儲存課表
        </button>
      </div>
    </div>

    <div class="card timetable-card">
      <!-- svelte-ignore a11y-no-noninteractive-tabindex -->
      <div class="table-wrapper" tabindex="0" role="group" aria-label="每週課表，可左右捲動">
        <table class="timetable">
          <thead>
            <tr>
              <th class="period-col">節次／時間</th>
              {#each days as day, d}
                <th class:today-th={d === todayCol}>
                  <span class="day-heading">
                    <span>週{day}</span>
                    {#if d === todayCol}
                      <span class="today-pill">今天</span>
                    {/if}
                  </span>
                </th>
              {/each}
            </tr>
          </thead>
          <tbody>
            {#each Array(periods) as _, p}
              <tr class:lunch-row={p === 4}>
                <td class="period-col">
                  <div class="period-meta">
                    <span class="period-pill" class:lunch-pill={p === 4}>{periodLabels[p]}</span>
                    {#if periodTimes[p]}
                      <span class="period-time">{periodTimes[p]}</span>
                    {/if}
                  </div>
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
</div>

<style>
  .header-actions {
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .timetable-card {
    padding: clamp(12px, 1.5vw, 24px);
  }
  .table-wrapper {
    overflow-x: auto;
  }
  .timetable {
    min-width: 40em;
    table-layout: fixed;
    width: 100%;
    border-collapse: collapse;
  }
  .timetable th {
    text-align: center;
    padding: 12px 8px;
    font-size: calc(var(--ui-font, 14px) * 14 / 14);
  }
  .today-th {
    background: var(--timetable-bg);
    color: var(--timetable);
    border-bottom-color: var(--timetable);
  }
  .day-heading {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
  }
  .today-pill {
    font-size: 0.78em;
    padding: 1px 8px;
    border-radius: 999px;
    background: var(--timetable);
    color: #ffffff;
    font-weight: 700;
  }
  .period-col {
    width: 8em;
    text-align: center;
  }
  .period-meta {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 3px;
  }
  .period-pill {
    display: inline-block;
    padding: 2px 9px;
    border-radius: 8px;
    background: var(--bg-subtle);
    color: var(--text-primary);
    font-weight: 700;
    font-size: calc(var(--ui-font, 14px) * 12.5 / 14);
  }
  .lunch-pill {
    background: var(--lunch-bg);
    color: var(--lunch);
  }
  .period-time {
    font-size: calc(var(--ui-font, 14px) * 11.5 / 14);
    color: var(--text-secondary);
    font-variant-numeric: tabular-nums;
  }
  .lunch-row td {
    background: var(--bg-subtle);
  }
  .cell {
    padding: 5px;
  }
  .today-cell {
    background: rgba(234, 247, 238, 0.45);
  }
  .cell-input {
    width: 100%;
    text-align: center;
    padding: 9px 6px;
    border: 1px solid var(--border);
    border-radius: 8px;
    font-size: calc(var(--ui-font, 14px) * 14 / 14);
    font-weight: 600;
    background: var(--bg-primary);
  }
  .cell-input:focus {
    background: #ffffff;
  }
</style>
