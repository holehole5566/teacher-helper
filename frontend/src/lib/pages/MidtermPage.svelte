<script lang="ts">
  import { onMount, onDestroy, tick } from 'svelte';
  import { Monitor, Save, Plus, Trash2, GraduationCap, Users, Bell, Clock, ChevronLeft, ChevronRight } from 'lucide-svelte';
  import { GetDailyDates, GetMidtermExam, GetSettings, GetStudents, SaveMidtermExam } from '../../../wailsjs/go/main/App';
  import { models } from '../../../wailsjs/go/models';
  import { verifyAndRun } from '../stores/auth';
  import { draftGuard, markDraftSaved, requestNavigation, dirty, saving } from '../stores/draft';

  export let presentation = false;
  export let initialDate = '';
  export let onDisplay: (date: string) => void = () => {};

  const labels = ['第 1 節', '第 2 節', '第 3 節', '第 4 節', '午休', '第 5 節', '第 6 節', '第 7 節'];
  let date = '';
  let today = '';
  let subjects: string[] = Array(8).fill('');
  let expected: number | undefined;
  let actual: number | undefined;
  let notes = '';
  let absents: { seat: string; reason: string }[] = [];
  let students: { seat_number: number; name: string }[] = [];
  let times: string[] = [];
  let currentPeriod = -1;
  let ready = false;
  let error = '';
  let clockInterval: ReturnType<typeof setInterval>;

  $: draft = JSON.stringify({ date, subjects, expected, actual, notes, absents });
  $: absent = expected != null && actual != null ? expected - actual : null;
  $: displayAbsents = absents
    .map((entry) => ({ seat: entry.seat.trim(), reason: entry.reason.trim() }))
    .filter((entry) => entry.seat || entry.reason);

  function updateCurrentPeriod() {
    currentPeriod = -1;
    if (!today || date !== today) return;
    const now = new Date();
    const nowMin = now.getHours() * 60 + now.getMinutes();
    for (let i = times.length - 1; i >= 0; i--) {
      if (!times[i]) continue;
      const [h, m] = times[i].split(':').map(Number);
      if (nowMin >= h * 60 + m) {
        currentPeriod = i;
        break;
      }
    }
  }

  function addAbsent() {
    absents = [...absents, { seat: '', reason: '' }];
  }

  function removeAbsent(index: number) {
    absents = absents.filter((_, i) => i !== index);
  }

  function formatSeat(seat: string): string {
    const trimmed = seat.trim();
    if (!trimmed) return '';
    return /^\d+$/.test(trimmed) ? `${trimmed}號` : trimmed;
  }

  async function load(next: string) {
    ready = false;
    error = '';
    date = next;
    try {
      const [record, settings, studentList] = await Promise.all([
        GetMidtermExam(next),
        GetSettings(),
        GetStudents(),
      ]);
      subjects = labels.map((_, i) => record.subjects?.[i] || '');
      expected = record.expected ?? undefined;
      actual = record.actual ?? undefined;
      notes = record.notes || '';
      absents = (record.absents || []).map((entry) => ({
        seat: entry.seat || '',
        reason: entry.reason || '',
      }));
      students = studentList || [];
      times = settings.period_times || [];
      updateCurrentPeriod();
      ready = true;
    } catch (e) {
      error = '載入失敗，請重新載入：' + String(e);
    }
  }

  function changeDate(next: string) {
    if (!next || next === date) return;
    requestNavigation(() => {
      load(next);
    });
  }

  function shiftDate(offsetDays: number) {
    if (!date) return;
    const [y, m, d] = date.split('-').map(Number);
    const next = new Date(y, m - 1, d + offsetDays);
    const yyyy = next.getFullYear();
    const mm = String(next.getMonth() + 1).padStart(2, '0');
    const dd = String(next.getDate()).padStart(2, '0');
    changeDate(`${yyyy}-${mm}-${dd}`);
  }

  async function save() {
    error = '';
    try {
      for (const count of [expected, actual]) {
        if (count != null && (!Number.isInteger(count) || count < 0))
          throw new Error('請填入 0 或正整數人數');
      }
      if (absent != null && absent < 0) throw new Error('實到不可大於應到');
      const cleanedAbsents = absents
        .map((entry) => ({ seat: entry.seat.trim(), reason: entry.reason.trim() }))
        .filter((entry) => entry.seat || entry.reason);
      const record = new models.MidtermExam({
        date,
        subjects,
        expected: expected ?? null,
        actual: actual ?? null,
        notes,
        absents: cleanedAbsents.map((entry) => new models.MidtermAbsent(entry)),
      });
      await verifyAndRun(() => SaveMidtermExam(record), '儲存期中考');
      absents = cleanedAbsents;
      await tick();
      markDraftSaved();
    } catch (e) {
      error = String(e);
      throw e;
    }
  }

  onMount(() => {
    (async () => {
      try {
        const dates = await GetDailyDates();
        today = dates[0];
        await load(initialDate || today);
      } catch (e) {
        error = '載入失敗：' + String(e);
      }
    })();
    clockInterval = setInterval(updateCurrentPeriod, 10000);
  });

  onDestroy(() => clearInterval(clockInterval));
</script>

<div class="page adaptive-page exam-page" class:presentation>
  {#if presentation}
    <!-- Presentation Mode: Single compact Exam Command Strip + Full-Height Dual Bento -->
    {#if error}<p class="error" role="alert">{error}</p>{/if}
    {#if !ready}
      <div class="empty-state">
        {error ? '無法顯示此日期的期中考資料。' : '載入期中考看板中…'}
        {#if error}<button class="btn-outline" on:click={() => load(date)}>重新載入</button>{/if}
      </div>
    {:else}
      <section class="exam-banner card" aria-label="期中考出席與資訊">
        <div class="banner-date">
          <span class="icon-badge accent"><GraduationCap size={20} /></span>
          <div class="banner-date-text">
            <span class="banner-label">期中考日期</span>
            <div class="date-stepper">
              <button
                type="button"
                class="date-step-btn"
                aria-label="前一天"
                title="前一天"
                on:click={() => shiftDate(-1)}
              >
                <ChevronLeft size={16} />
              </button>
              <strong class="banner-value">{date}</strong>
              <button
                type="button"
                class="date-step-btn"
                aria-label="後一天"
                title="後一天"
                on:click={() => shiftDate(1)}
              >
                <ChevronRight size={16} />
              </button>
            </div>
          </div>
        </div>

        <div class="banner-stats">
          <div class="stat-pill">
            <span class="stat-label">應到</span>
            <strong class="stat-num">{expected ?? '—'}</strong>
            <span class="stat-unit">人</span>
          </div>
          <div class="stat-pill stat-present">
            <span class="stat-label">實到</span>
            <strong class="stat-num">{actual ?? '—'}</strong>
            <span class="stat-unit">人</span>
          </div>
          <div class="stat-pill" class:stat-absent={absent != null && absent > 0}>
            <span class="stat-label">未到</span>
            <strong class="stat-num">{absent ?? '—'}</strong>
            <span class="stat-unit">人</span>
          </div>
        </div>

        {#if displayAbsents.length > 0}
          <div class="banner-absents">
            <span class="absent-display-label">未到名單</span>
            <ul class="absent-list" aria-label="未到座號與原因">
              {#each displayAbsents as entry}
                <li class="absent-chip">
                  {#if entry.seat}<span class="absent-seat">{formatSeat(entry.seat)}</span>{/if}{#if entry.reason}<span class="absent-reason">{entry.seat ? `（${entry.reason}）` : entry.reason}</span>{/if}
                </li>
              {/each}
            </ul>
          </div>
        {/if}
      </section>

      <div class="presentation-grid">
        <section class="card schedule-panel" aria-label="期中考時間表">
          <table>
            <caption class="sr-only">{date} 期中考時間表</caption>
            <thead>
              <tr>
                <th scope="col" class="col-period">節次</th>
                <th scope="col" class="col-time">開始時間</th>
                <th scope="col" class="col-subject">考試科目／自習</th>
              </tr>
            </thead>
            <tbody>
              {#each labels as label, i}
                <tr
                  class:rest={i === 4}
                  class:current={i === currentPeriod}
                >
                  <th scope="row" class="col-period">
                    <span class="period-chip">{label}</span>
                  </th>
                  <td class="col-time">{times[i] || '未設定'}</td>
                  <td class="col-subject">
                    <span class="subject-cell">
                      <span>{subjects[i] || (i === 4 ? '午休' : '未安排')}</span>
                      {#if i === currentPeriod}
                        <span class="now-pill">進行中</span>
                      {/if}
                    </span>
                  </td>
                </tr>
              {/each}
            </tbody>
          </table>
        </section>

        <aside class="card notes-panel" aria-labelledby="exam-notes-display-title">
          <div class="notes-header">
            <span class="icon-badge review"><Bell size={20} /></span>
            <h3 id="exam-notes-display-title">考試注意事項</h3>
          </div>
          {#if notes.trim()}
            <p class="notes-content">{notes}</p>
          {:else}
            <p class="notes-empty">尚無注意事項</p>
          {/if}
        </aside>
      </div>
    {/if}
  {:else}
    <!-- Workspace Edit Mode -->
    <div class="page-container">
      <div class="page-header-bar">
        <div class="page-title-group">
          <h2 class="page-title">期中考安排</h2>
          <p class="page-subtitle">按日期設定考試科目、應到實到人數與考場注意事項，時間沿用系統設定。</p>
        </div>
        <div class="header-actions">
          <div class="date-picker-inline">
            <label for="exam-date">考試日期</label>
            <input
              id="exam-date"
              type="date"
              value={date}
              disabled={$saving}
              on:change={(event) => {
                const next = event.currentTarget.value;
                event.currentTarget.value = date;
                changeDate(next);
              }}
            />
          </div>
          <button
            type="button"
            class="btn-primary"
            disabled={!ready || $saving}
            on:click={() => requestNavigation(() => onDisplay(date))}
          >
            <Monitor size={16} /> 白板展示
          </button>
        </div>
      </div>

      {#if error}<p class="error" role="alert">{error}</p>{/if}
      {#if !ready}
        <div class="empty-state">
          {error ? '無法顯示此日期的期中考資料。' : '載入中…'}
          {#if error}<button class="btn-outline" on:click={() => load(date)}>重新載入</button>{/if}
        </div>
      {:else}
        {#key date}
          <form
            class="editor-form"
            use:draftGuard={{ value: draft, ready, save }}
            on:submit|preventDefault={() => {
              save().catch(() => {});
            }}
          >
            <div class="editor-grid">
              <!-- Left column: Attendance + Notes -->
              <div class="editor-left">
                <section class="card">
                  <div class="card-heading">
                    <span class="icon-badge accent"><Users size={18} /></span>
                    <h3>全日出席人數</h3>
                    <button
                      type="button"
                      class="btn-outline btn-sm add-absent-btn"
                      on:click={addAbsent}
                    >
                      <Plus size={14} /> 新增未到
                    </button>
                  </div>

                  <div class="attendance-counts">
                    <label for="exam-expected">
                      <span>應到（人）</span>
                      <input
                        id="exam-expected"
                        name="expected"
                        type="number"
                        min="0"
                        step="1"
                        bind:value={expected}
                        placeholder="尚未填寫"
                      />
                    </label>
                    <label for="exam-actual">
                      <span>實到（人）</span>
                      <input
                        id="exam-actual"
                        name="actual"
                        type="number"
                        min="0"
                        step="1"
                        bind:value={actual}
                        placeholder="尚未填寫"
                      />
                    </label>
                    <div class="absent-calc">
                      <span class="calc-label">未到人數</span>
                      <strong class="calc-val" class:has-absent={absent != null && absent > 0}>
                        {absent ?? '—'} 人
                      </strong>
                    </div>
                  </div>

                  {#if absents.length > 0}
                    <div class="absent-editor-list">
                      {#each absents as entry, i}
                        <div class="absent-editor-row">
                          <label for={'exam-absent-seat-' + i}>座號</label>
                          <input
                            id={'exam-absent-seat-' + i}
                            name={'absent-seat-' + i}
                            class="seat-input"
                            type="text"
                            inputmode="numeric"
                            list="exam-seats"
                            bind:value={entry.seat}
                            placeholder="座號"
                          />
                          <label for={'exam-absent-reason-' + i}>原因</label>
                          <input
                            id={'exam-absent-reason-' + i}
                            name={'absent-reason-' + i}
                            class="reason-input"
                            type="text"
                            list="exam-absent-reasons"
                            bind:value={entry.reason}
                            placeholder="例：病假、事假"
                          />
                          <button
                            type="button"
                            class="btn-outline remove-absent-btn"
                            aria-label={'刪除第 ' + (i + 1) + ' 筆未到紀錄'}
                            on:click={() => removeAbsent(i)}
                          >
                            <Trash2 size={15} />
                          </button>
                        </div>
                      {/each}
                    </div>
                  {:else if absent != null && absent > 0}
                    <p class="description absent-hint">可點擊「新增未到」填寫未到座號與假別。</p>
                  {/if}
                </section>

                <section class="card notes-editor">
                  <div class="card-heading">
                    <span class="icon-badge review"><Bell size={18} /></span>
                    <label for="exam-notes" class="heading-label">考試注意事項</label>
                  </div>
                  <p class="description field-help" id="exam-notes-help">
                    可輸入考試規則、作答提醒或交卷方式（支援換行），將於白板展示右側醒目顯示。
                  </p>
                  <textarea
                    id="exam-notes"
                    rows="6"
                    bind:value={notes}
                    aria-describedby="exam-notes-help"
                    placeholder={'例如：\n1. 請將課本與文具收進抽屜\n2. 作答完畢請反蓋考卷並安靜檢查'}
                  ></textarea>
                </section>
              </div>

              <!-- Right column: 8-period exam schedule -->
              <section class="card editor-schedule">
                <div class="card-heading">
                  <span class="icon-badge timetable"><Clock size={18} /></span>
                  <h3>各節考試科目／自習</h3>
                </div>
                <table class="edit-table">
                  <caption class="sr-only">期中考時間表設定</caption>
                  <thead>
                    <tr>
                      <th scope="col" style="width: 88px;">節次</th>
                      <th scope="col" style="width: 96px;">開始時間</th>
                      <th scope="col">考試科目／自習</th>
                    </tr>
                  </thead>
                  <tbody>
                    {#each labels as label, i}
                      <tr class:rest={i === 4}>
                        <th scope="row">
                          <label for={'exam-subject-' + i}>{label}</label>
                        </th>
                        <td class="time-cell">{times[i] || '未設定'}</td>
                        <td>
                          <input
                            id={'exam-subject-' + i}
                            class="subject-input"
                            type="text"
                            list="exam-subjects"
                            bind:value={subjects[i]}
                            placeholder={i === 4 ? '午休' : '輸入科目或選擇自習'}
                          />
                        </td>
                      </tr>
                    {/each}
                  </tbody>
                </table>
              </section>
            </div>

            <datalist id="exam-seats">
              {#each students as s}<option value={String(s.seat_number)}>{s.seat_number}號 {s.name}</option>{/each}
            </datalist>
            <datalist id="exam-absent-reasons">
              <option value="病假" /><option value="事假" /><option value="公假" /><option value="喪假" /><option value="遲到" />
            </datalist>
            <datalist id="exam-subjects">
              <option value="自習" /><option value="國語" /><option value="數學" /><option value="英語" /><option value="自然" /><option value="社會" />
            </datalist>

            <div class="save-bar card">
              <span class="save-status" class:is-dirty={$dirty}>
                {$dirty ? '有尚未儲存的修改' : '所有內容皆已儲存'}
              </span>
              <button class="btn-primary" type="submit" disabled={$saving || !$dirty}>
                <Save size={16} /> 儲存期中考
              </button>
            </div>
          </form>
        {/key}
      {/if}
    </div>
  {/if}
</div>

<style>
  .exam-page {
    overflow-y: auto;
  }

  .exam-page.presentation {
    display: flex;
    flex-direction: column;
    gap: clamp(10px, 1.4dvh, 18px);
    height: 100%;
    min-height: 0;
    overflow: hidden;
    padding: 0;
  }

  .error {
    color: var(--danger);
    background: var(--danger-bg);
    border: 1px solid var(--danger-border);
    padding: 10px 14px;
    border-radius: var(--radius);
    margin-bottom: 12px;
    font-weight: 600;
  }

  .sr-only {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    overflow: hidden;
    clip-path: inset(50%);
    white-space: nowrap;
  }

  /* ==================== PRESENTATION MODE ==================== */
  .exam-banner {
    flex-shrink: 0;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: clamp(8px, 1.2dvw, 20px);
    padding: clamp(8px, 0.95dvh, 14px) clamp(14px, 1.6dvw, 24px);
  }

  .banner-date {
    display: flex;
    align-items: center;
    gap: 12px;
  }
  .banner-date-text {
    display: flex;
    flex-direction: column;
    line-height: 1.2;
  }
  .banner-label {
    font-size: clamp(0.75rem, 0.6rem + 0.3dvw, 0.95rem);
    font-weight: 600;
    color: var(--text-secondary);
  }
  .banner-value {
    font-size: clamp(1.1rem, 0.85rem + 0.7dvw, 1.85rem);
    font-weight: 800;
    font-variant-numeric: tabular-nums;
  }
  .date-stepper {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    margin-top: 2px;
  }
  .date-step-btn {
    min-height: 28px;
    min-width: 28px;
    padding: 2px;
    border-radius: 7px;
    background: var(--bg-subtle);
    border: 1px solid var(--border);
    color: var(--text-secondary);
  }
  .date-step-btn:hover {
    background: var(--accent-soft);
    border-color: var(--accent-border);
    color: var(--accent);
  }

  .banner-stats {
    display: flex;
    align-items: center;
    gap: clamp(8px, 1.2dvw, 20px);
    flex-wrap: wrap;
  }
  .stat-pill {
    display: inline-flex;
    align-items: baseline;
    gap: 6px;
    padding: clamp(5px, 0.7dvh, 10px) clamp(12px, 1.3dvw, 20px);
    border-radius: 12px;
    background: var(--bg-subtle);
    border: 1px solid var(--border);
    font-variant-numeric: tabular-nums;
  }
  .stat-present {
    background: var(--timetable-bg);
    border-color: var(--timetable-border);
  }
  .stat-absent {
    background: var(--danger-bg);
    border-color: var(--danger-border);
  }
  .stat-label {
    font-size: clamp(0.85rem, 0.65rem + 0.45dvw, 1.25rem);
    font-weight: 700;
    color: var(--text-secondary);
  }
  .stat-num {
    font-size: clamp(1.4rem, 1rem + min(1.2dvw, 1.8dvh), 2.6rem);
    font-weight: 800;
    color: var(--text-primary);
    line-height: 1;
  }
  .stat-present .stat-num { color: var(--timetable); }
  .stat-absent .stat-num { color: var(--danger); }
  .stat-unit {
    font-size: clamp(0.8rem, 0.6rem + 0.35dvw, 1.1rem);
    color: var(--text-secondary);
    font-weight: 600;
  }

  .banner-absents {
    display: flex;
    align-items: center;
    gap: 10px;
    flex-wrap: wrap;
  }
  .absent-display-label {
    font-size: clamp(0.85rem, 0.65rem + 0.4dvw, 1.2rem);
    font-weight: 700;
    color: var(--danger);
  }
  .absent-list {
    list-style: none;
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }
  .absent-chip {
    display: inline-flex;
    align-items: baseline;
    gap: 2px;
    background: var(--danger-bg);
    color: #991b1b;
    border: 1px solid var(--danger-border);
    border-radius: 999px;
    padding: 4px 14px;
    font-size: clamp(0.95rem, 0.75rem + 0.55dvw, 1.45rem);
    font-variant-numeric: tabular-nums;
  }
  .absent-seat { font-weight: 800; }
  .absent-reason { font-weight: 600; }

  /* Full-Height Dual Bento Presentation Grid */
  .presentation-grid {
    flex: 1 1 0%;
    min-height: 0;
    display: grid;
    grid-template-columns: minmax(0, 1.22fr) minmax(0, 0.78fr);
    grid-template-rows: minmax(0, 1fr);
    gap: clamp(14px, 1.8dvw, 28px);
    align-items: stretch;
  }

  .schedule-panel {
    min-inline-size: 0;
    min-block-size: 0;
    height: 100%;
    padding: 0;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    container: schedule / size;
    border-radius: var(--radius-xl);
  }

  .schedule-panel table {
    display: flex;
    flex-direction: column;
    width: 100%;
    height: 100%;
    border-collapse: collapse;
    font-size: clamp(1.25rem, 0.65rem + min(1.5dvw, 2.5dvh), 2.9rem);
  }
  .schedule-panel thead {
    flex-shrink: 0;
    background: var(--bg-subtle);
    border-bottom: 2px solid var(--border);
  }
  .schedule-panel tbody {
    flex: 1 1 0%;
    min-height: 0;
    display: grid;
    grid-template-rows: repeat(8, minmax(0, 1fr));
  }
  .schedule-panel tr {
    display: grid;
    grid-template-columns: minmax(110px, 0.24fr) minmax(110px, 0.24fr) minmax(0, 1fr);
    align-items: center;
  }
  .schedule-panel thead th {
    font-size: 0.62em;
    font-weight: 700;
    color: var(--text-secondary);
    border-bottom: none;
    padding: clamp(8px, 0.95dvh, 14px) clamp(14px, 1.6dvw, 26px);
    text-align: left;
  }
  .schedule-panel tbody tr {
    border-bottom: 1px solid var(--border);
  }
  .schedule-panel tbody tr:last-child {
    border-bottom: none;
  }
  .schedule-panel tbody th,
  .schedule-panel tbody td {
    padding: clamp(4px, 0.7dvh, 14px) clamp(14px, 1.6dvw, 26px);
    border-bottom: none;
    background: transparent;
  }
  .schedule-panel tbody tr.rest {
    background: var(--bg-subtle);
  }
  .schedule-panel tbody tr.current {
    background: var(--timetable-bg);
  }
  .schedule-panel tbody tr:hover td,
  .schedule-panel tbody tr:hover th {
    background: transparent;
  }

  .col-period { width: auto; }
  .col-time { width: auto; color: var(--text-secondary); font-weight: 600; }
  .col-subject { width: auto; font-weight: 800; color: var(--text-primary); }

  .period-chip {
    display: inline-flex;
    align-items: center;
    padding: 0.16em 0.55em;
    border-radius: 10px;
    background: var(--bg-subtle);
    color: var(--text-primary);
    font-weight: 800;
    font-size: 0.85em;
  }
  .schedule-panel tbody tr.current .period-chip {
    background: var(--timetable);
    color: #ffffff;
  }
  .subject-cell {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
  }
  .now-pill {
    font-size: 0.55em;
    font-weight: 800;
    background: var(--timetable);
    color: #ffffff;
    padding: 0.25em 0.7em;
    border-radius: 999px;
    flex-shrink: 0;
  }

  @supports (font-size: 1cqb) {
    .schedule-panel table {
      font-size: clamp(1.25rem, 0.55rem + min(2.3cqi, 3.6cqb), 3rem);
    }
    .schedule-panel tbody th,
    .schedule-panel tbody td {
      padding: clamp(4px, 0.8cqb, 16px) clamp(14px, 2cqi, 28px);
    }
  }

  .notes-panel {
    min-inline-size: 0;
    min-block-size: 0;
    display: flex;
    flex-direction: column;
    gap: clamp(12px, 1.5dvh, 22px);
    padding: clamp(18px, 2.2dvh, 32px) clamp(18px, 2dvw, 32px);
    background: #fffdf7;
    border: 1px solid #eadec6;
    border-radius: var(--radius-xl);
    overflow-y: auto;
    container: notes / size;
  }
  .notes-header {
    display: flex;
    align-items: center;
    gap: 12px;
    padding-bottom: clamp(10px, 1.2dvh, 16px);
    border-bottom: 2px solid #efe4ce;
    flex-shrink: 0;
  }
  .notes-panel h3 {
    font-size: clamp(1.25rem, 0.85rem + min(1.1dvw, 1.7dvh), 2.3rem);
    font-weight: 800;
    color: var(--text-primary);
  }
  .notes-content {
    white-space: pre-wrap;
    overflow-wrap: anywhere;
    font-size: clamp(1.15rem, 0.8rem + min(1.05dvw, 1.6dvh), 2.2rem);
    line-height: 1.72;
    font-weight: 600;
    color: var(--text-primary);
  }
  @supports (font-size: 1cqb) {
    .notes-content {
      font-size: clamp(1.35rem, 0.7rem + min(2.6cqi, 3.2cqb), 3rem);
    }
  }
  .notes-empty {
    color: var(--text-secondary);
    font-size: clamp(1rem, 0.85rem + 0.5dvw, 1.4rem);
  }

  @container workspace (max-width: 860px) {
    .exam-page.presentation { overflow-y: auto; }
    .presentation-grid {
      flex: none;
      grid-template-columns: minmax(0, 1fr);
      grid-template-rows: auto auto;
    }
    .schedule-panel { height: auto; container-type: inline-size; }
    .schedule-panel table { height: auto; }
  }

  /* ==================== WORKSPACE EDIT MODE ==================== */
  .header-actions {
    display: flex;
    align-items: center;
    gap: 12px;
    flex-wrap: wrap;
  }
  .date-picker-inline {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: var(--bg-secondary);
    border: 1px solid var(--border);
    padding: 4px 10px 4px 14px;
    border-radius: var(--radius);
  }
  .date-picker-inline label {
    font-weight: 600;
    color: var(--text-secondary);
    font-size: calc(var(--ui-font, 14px) * 13 / 14);
    white-space: nowrap;
  }
  .date-picker-inline input {
    border: none;
    padding: 4px 6px;
    min-height: 30px !important;
    box-shadow: none !important;
  }

  .editor-form {
    display: flex;
    flex-direction: column;
    gap: 18px;
  }
  .editor-grid {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: 18px;
    align-items: start;
  }
  @container workspace (min-width: 1020px) {
    .editor-grid {
      grid-template-columns: minmax(0, 1fr) minmax(0, 1.05fr);
    }
  }
  .editor-left {
    display: flex;
    flex-direction: column;
    gap: 18px;
    min-width: 0;
  }
  .card-heading {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 14px;
  }
  .card-heading h3,
  .heading-label {
    font-size: calc(var(--ui-font, 14px) * 16 / 14);
    font-weight: 700;
    color: var(--text-primary);
  }
  .add-absent-btn {
    margin-inline-start: auto;
  }

  .attendance-counts {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
    gap: 12px;
    align-items: end;
  }
  .attendance-counts label {
    display: flex;
    flex-direction: column;
    gap: 6px;
    font-size: calc(var(--ui-font, 14px) * 13 / 14);
    font-weight: 600;
    color: var(--text-secondary);
  }
  .attendance-counts input {
    width: 100%;
  }
  .absent-calc {
    display: flex;
    flex-direction: column;
    gap: 4px;
    padding: 8px 14px;
    background: var(--bg-subtle);
    border-radius: var(--radius);
    border: 1px solid var(--border);
  }
  .calc-label {
    font-size: calc(var(--ui-font, 14px) * 12 / 14);
    color: var(--text-secondary);
    font-weight: 600;
  }
  .calc-val {
    font-size: calc(var(--ui-font, 14px) * 18 / 14);
    font-weight: 800;
    color: var(--text-primary);
    font-variant-numeric: tabular-nums;
  }
  .calc-val.has-absent {
    color: var(--danger);
  }

  .absent-editor-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
    margin-top: 14px;
    padding-top: 14px;
    border-top: 1px solid var(--border);
  }
  .absent-editor-row {
    display: grid;
    grid-template-columns: auto minmax(76px, 100px) auto minmax(0, 1fr) auto;
    align-items: center;
    gap: 8px 10px;
  }
  .absent-editor-row label {
    font-size: calc(var(--ui-font, 14px) * 13 / 14);
    font-weight: 600;
    color: var(--text-secondary);
    white-space: nowrap;
  }
  .remove-absent-btn {
    padding: 6px 10px;
    color: var(--danger);
    border-color: var(--danger-border);
  }
  .remove-absent-btn:hover {
    background: var(--danger-bg);
  }
  .absent-hint {
    margin-top: 10px;
    font-size: calc(var(--ui-font, 14px) * 13 / 14);
    color: var(--text-secondary);
  }

  .field-help {
    color: var(--text-secondary);
    font-size: calc(var(--ui-font, 14px) * 13 / 14);
    margin-bottom: 10px;
  }
  .notes-editor textarea {
    display: block;
    width: 100%;
    resize: vertical;
    line-height: 1.65;
  }

  .edit-table th,
  .edit-table td {
    padding: 8px 10px;
  }
  .edit-table tr.rest {
    background: var(--bg-subtle);
  }
  .time-cell {
    color: var(--text-secondary);
    font-weight: 600;
    font-variant-numeric: tabular-nums;
  }
  .subject-input {
    width: 100%;
  }

  .save-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 12px;
    padding: 14px 20px;
  }
  .save-status {
    font-weight: 600;
    color: var(--text-secondary);
  }
  .save-status.is-dirty {
    color: var(--review);
  }

  @container workspace (max-width: 580px) {
    .absent-editor-row {
      grid-template-columns: auto minmax(0, 1fr);
    }
    .remove-absent-btn {
      grid-column: 1 / -1;
    }
  }
</style>
