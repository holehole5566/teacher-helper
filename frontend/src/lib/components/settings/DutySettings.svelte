<script lang="ts">
  import { draftGuard, markDraftSaved } from '../../stores/draft';
  import { onMount } from 'svelte';
  import { GetSettings, SaveSettings } from '../../../../wailsjs/go/main/App';
  import { verifyAndRun } from '../../stores/auth';
  import { Save, Check } from 'lucide-svelte';

  let ready = false;
  let semesterStart = '';
  let dutyGroupSize = 2;
  let dutyStartNumber = 1;
  let lunchGroupSize = 5;
  let lunchStartNumber = 1;
  let mealBucketsStr = '';
  let saved = false;

  $: previewBuckets = mealBucketsStr
    .split(/[,，]/)
    .map((b: string) => b.trim())
    .filter((b: string) => b);

  async function loadSettings() {
    const s = await GetSettings();
    semesterStart = s.semester_start_date || '';
    dutyGroupSize = s.duty_group_size || 2;
    dutyStartNumber = s.duty_start_number || 1;
    lunchGroupSize = s.lunch_group_size || 5;
    lunchStartNumber = s.lunch_start_number || 1;
    mealBucketsStr = (s.meal_buckets || []).join('，');
  }

  async function handleSave() {
    const buckets = previewBuckets;

    if (buckets.length > 0 && buckets.length !== lunchGroupSize) {
      if (!confirm(`餐桶數量（${buckets.length}）與抬餐每組人數（${lunchGroupSize}）不一致，確定要儲存嗎？`)) {
        return;
      }
    }

    try {
      await verifyAndRun(async () => {
        const current = await GetSettings();
        await SaveSettings(Object.assign(current, {
          semester_start_date: semesterStart,
          duty_group_size: dutyGroupSize,
          duty_start_number: dutyStartNumber,
          lunch_group_size: lunchGroupSize,
          lunch_start_number: lunchStartNumber,
          meal_buckets: buckets,
        }));
      }, '儲存值日設定');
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

<div class="settings-section" use:draftGuard={{ value: JSON.stringify([semesterStart, dutyGroupSize, dutyStartNumber, lunchGroupSize, lunchStartNumber, mealBucketsStr]), ready, save: handleSave }}>
  <div class="section-head">
    <h3 class="section-title">值日與抬餐規則</h3>
    <p class="section-desc">設定學期起始日與每日值日、每週抬餐的輪替方式</p>
  </div>

  <div class="form-group">
    <label for="semester-start">學期開始日期</label>
    <input id="semester-start" type="date" bind:value={semesterStart} />
  </div>

  <div class="group-box">
    <span class="group-label">值日生設定（每日輪替）</span>
    <div class="form-row">
      <div class="form-group">
        <label for="duty-size">每組人數</label>
        <input id="duty-size" type="number" min="1" bind:value={dutyGroupSize} />
      </div>
      <div class="form-group">
        <label for="duty-start">起始座號</label>
        <input id="duty-start" type="number" min="1" bind:value={dutyStartNumber} />
      </div>
    </div>
  </div>

  <div class="group-box">
    <span class="group-label">抬餐設定（每週輪替）</span>
    <div class="form-row">
      <div class="form-group">
        <label for="lunch-size">每組人數</label>
        <input id="lunch-size" type="number" min="1" bind:value={lunchGroupSize} />
      </div>
      <div class="form-group">
        <label for="lunch-start">起始座號</label>
        <input id="lunch-start" type="number" min="1" bind:value={lunchStartNumber} />
      </div>
    </div>

    <div class="form-group" style="margin-bottom: 0;">
      <label for="meal-buckets">餐桶名稱（以逗號分隔）</label>
      <input id="meal-buckets" type="text" bind:value={mealBucketsStr} placeholder="飯，菜1，菜2，湯，餐具" />
      {#if previewBuckets.length > 0}
        <div class="bucket-preview">
          {#each previewBuckets as b}
            <span class="bucket-pill">{b}</span>
          {/each}
        </div>
      {/if}
    </div>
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

  .group-box {
    background: var(--bg-subtle);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 16px;
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .group-label {
    font-size: 12px;
    font-weight: 700;
    color: var(--accent);
    letter-spacing: 0.03em;
  }

  .form-row {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 14px;
  }

  .group-box .form-group {
    margin-bottom: 0;
  }

  .bucket-preview {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    margin-top: 10px;
  }

  .bucket-pill {
    font-size: 11.5px;
    font-weight: 600;
    background: var(--warning-soft);
    color: #92400e;
    border: 1px solid var(--warning-border);
    padding: 2px 10px;
    border-radius: 999px;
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
