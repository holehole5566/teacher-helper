<script lang="ts">
  import { draftGuard, markDraftSaved } from '../../stores/draft';
  import { onMount } from 'svelte';
  import { GetSettings, SaveSettings } from '../../../../wailsjs/go/main/App';
  import { verifyAndRun } from '../../stores/auth';
  import { Save, Check, Plus, X } from 'lucide-svelte';

  let ready = false;
  let countdownTimes: string[] = [];
  let periodTimes: string[] = ['', '', '', '', '', '', '', ''];
  const periodTimeLabels = ['第 1 節', '第 2 節', '第 3 節', '第 4 節', '午休', '第 5 節', '第 6 節', '第 7 節'];
  let newTime = '';
  let saved = false;

  async function loadSettings() {
    const s = await GetSettings();
    countdownTimes = (s.countdown_times || []).slice().sort();
    const pt = s.period_times || [];
    for (let i = 0; i < 8; i++) periodTimes[i] = pt[i] || '';
    periodTimes = periodTimes;
  }

  function addTime() {
    const t = newTime.trim();
    if (t && /^\d{2}:\d{2}$/.test(t) && !countdownTimes.includes(t)) {
      countdownTimes = [...countdownTimes, t].sort();
      newTime = '';
    }
  }

  function removeTime(t: string) {
    countdownTimes = countdownTimes.filter(x => x !== t);
  }

  async function handleSave() {
    try {
      await verifyAndRun(async () => {
        const current = await GetSettings();
        await SaveSettings(Object.assign(current, {
          countdown_times: countdownTimes,
          period_times: periodTimes,
        }));
      }, '儲存課程時間設定');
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
    loadSettings()
      .then(() => { ready = true; })
      .catch((e) => alert('載入失敗，請重新開啟此頁：' + e));
  });
</script>

<div class="settings-section" use:draftGuard={{ value: JSON.stringify([countdownTimes, periodTimes]), ready, save: handleSave }}>
  <div class="section-head">
    <h3 class="section-title">課程時間與倒數觸發點</h3>
    <p class="section-desc">設定每節上課開始時間，並指定上課前 1 分鐘自動彈出倒數的時間點</p>
  </div>

  <div class="form-group">
    <span class="field-label">每節上課時間</span>
    <div class="period-grid">
      {#each periodTimes as _, i}
        <div class="period-input" class:lunch={i === 4}>
          <span class="period-label">{periodTimeLabels[i]}</span>
          <input type="time" bind:value={periodTimes[i]} />
        </div>
      {/each}
    </div>
  </div>

  <div class="form-group">
    <span class="field-label">上課倒數時間點（到達前 1 分鐘自動開始 60 秒倒數）</span>
    <div class="inline-form" style="max-width: 280px;">
      <input type="time" bind:value={newTime} />
      <button class="btn-secondary" on:click={addTime} disabled={!newTime}>
        <Plus size={14} />
        新增
      </button>
    </div>

    {#if countdownTimes.length > 0}
      <div class="time-tags">
        {#each countdownTimes as t}
          <span class="time-tag">
            {t}
            <button class="tag-remove" on:click={() => removeTime(t)} title="移除">
              <X size={12} />
            </button>
          </span>
        {/each}
      </div>
    {:else}
      <p class="empty-hint">尚未設定任何倒數時間點</p>
    {/if}
  </div>

  <div class="form-actions">
    <button class="btn-primary save-btn" on:click={handleSave}>
      <Save size={15} />
      儲存設定
    </button>
    {#if saved}
      <span class="save-ok"><Check size={15} /> 已儲存</span>
    {/if}
  </div>
</div>

<style>
  .settings-section {
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  .section-head {
    padding-bottom: 12px;
    border-bottom: 1px solid var(--border);
  }

  .section-title {
    font-size: 16px;
    font-weight: 700;
    margin: 0;
  }

  .section-desc {
    font-size: 12.5px;
    color: var(--text-secondary);
    margin-top: 2px;
  }

  .field-label {
    display: block;
    font-size: 13px;
    font-weight: 600;
    margin-bottom: 8px;
    color: var(--text-primary);
  }

  .period-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 10px;
  }

  .period-input {
    display: flex;
    align-items: center;
    gap: 10px;
    background: var(--bg-subtle);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 7px 12px;
  }

  .period-input.lunch {
    background: #fffdf5;
    border-color: var(--warning-border);
  }

  .period-label {
    font-size: 12.5px;
    font-weight: 700;
    color: var(--text-secondary);
    white-space: nowrap;
    min-width: 44px;
  }

  .period-input.lunch .period-label {
    color: #b45309;
  }

  .period-input input {
    flex: 1;
    padding: 4px 6px;
    font-size: 13.5px;
    font-variant-numeric: tabular-nums;
    border: none;
    background: transparent;
    box-shadow: none;
  }

  .time-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 12px;
  }

  .time-tag {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    background: var(--accent-soft);
    border: 1px solid var(--accent-border);
    color: var(--accent);
    border-radius: 999px;
    padding: 5px 10px 5px 13px;
    font-size: 13px;
    font-weight: 700;
    font-variant-numeric: tabular-nums;
  }

  .tag-remove {
    background: transparent;
    color: var(--accent);
    padding: 2px;
    border-radius: 50%;
  }

  .tag-remove:hover {
    background: rgba(15, 118, 110, 0.15);
  }

  .empty-hint {
    font-size: 12.5px;
    color: var(--text-tertiary);
    margin-top: 8px;
  }

  .form-actions {
    display: flex;
    align-items: center;
    gap: 12px;
    padding-top: 4px;
  }

  .save-btn {
    padding: 9px 22px;
    font-size: 13.5px;
    font-weight: 600;
  }
</style>
