<script lang="ts">
  import { onMount, tick } from 'svelte';
  import { Monitor, Save, Plus, Trash2 } from 'lucide-svelte';
  import { GetDailyDates, GetMidtermExam, GetSettings, GetStudents, SaveMidtermExam } from '../../../wailsjs/go/main/App';
  import { models } from '../../../wailsjs/go/models';
  import { verifyAndRun } from '../stores/auth';
  import { draftGuard, markDraftSaved, requestNavigation, dirty, saving } from '../stores/draft';
  import Clock from '../components/Clock.svelte';

  export let presentation = false;
  export let initialDate = '';
  export let onDisplay: (date: string) => void = () => {};
  const labels = ['第1節', '第2節', '第3節', '第4節', '午休', '第5節', '第6節', '第7節'];
  let date = '';
  let subjects: string[] = Array(8).fill('');
  let expected: number | undefined;
  let actual: number | undefined;
  let notes = '';
  let absents: { seat: string; reason: string }[] = [];
  let students: { seat_number: number; name: string }[] = [];
  let times: string[] = [];
  let ready = false;
  let error = '';
  $: draft = JSON.stringify({ date, subjects, expected, actual, notes, absents });
  $: absent = expected != null && actual != null ? expected - actual : null;
  $: displayAbsents = absents
    .map((entry) => ({ seat: entry.seat.trim(), reason: entry.reason.trim() }))
    .filter((entry) => entry.seat || entry.reason);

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
    ready = false; error = ''; date = next;
    try {
      const [record, settings, studentList] = await Promise.all([GetMidtermExam(next), GetSettings(), GetStudents()]);
      subjects = labels.map((_, i) => record.subjects?.[i] || '');
      expected = record.expected ?? undefined;
      actual = record.actual ?? undefined;
      notes = record.notes || '';
      absents = (record.absents || []).map((entry) => ({ seat: entry.seat || '', reason: entry.reason || '' }));
      students = studentList || [];
      times = settings.period_times || [];
      ready = true;
    } catch (e) { error = '載入失敗，請重新載入：' + String(e); }
  }
  function changeDate(next: string) {
    if (!next || next === date) return;
    requestNavigation(() => { load(next); });
  }
  async function save() {
    error = '';
    try {
      for (const count of [expected, actual]) {
        if (count != null && (!Number.isInteger(count) || count < 0)) throw new Error('請填入 0 或正整數人數');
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
    } catch (e) { error = String(e); throw e; }
  }
  onMount(() => {
    (async () => {
      try { await load(initialDate || (await GetDailyDates())[0]); }
      catch (e) { error = '載入失敗：' + String(e); }
    })();
  });
</script>

<div class="page adaptive-page exam-page" class:presentation>
  <div class="heading">
    <div><h2 class="page-title">期中考</h2><p class="description">{presentation ? date : '按日期安排考試或自習，時間沿用設定中的每節上課時間。'}</p></div>
    {#if presentation}
      <Clock presentation />
    {:else}
      <button class="btn-primary" disabled={!ready || $saving} on:click={() => requestNavigation(() => onDisplay(date))}><Monitor size={16} /> 獨立展示</button>
    {/if}
  </div>
  {#if !presentation}
    <div class="date-picker"><label for="exam-date">考試日期</label><input id="exam-date" type="date" value={date} disabled={$saving} on:change={(event) => { const next = event.currentTarget.value; event.currentTarget.value = date; changeDate(next); }} /></div>
  {/if}
  {#if error}<p class="error" role="alert">{error}</p>{/if}
  {#if !ready}
    <div class="empty-state">{error ? '無法顯示此日期的期中考資料。' : '載入中…'}{#if error}<button class="btn-outline" on:click={() => load(date)}>重新載入</button>{/if}</div>
  {:else if presentation}
    <div class="attendance reading" aria-label="全日出席人數">
      <div class="attendance-summary">
        <p>應到 <strong>{expected ?? '—'}</strong> 人</p><p>實到 <strong>{actual ?? '—'}</strong> 人</p><p>未到 <strong>{absent ?? '—'}</strong> 人</p>
      </div>
      {#if displayAbsents.length > 0}
        <div class="absent-display">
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
    </div>
    <div class="presentation-grid">
      <div class="schedule-panel">
        <table><caption class="sr-only">{date} 期中考時間表</caption><thead><tr><th scope="col">節次</th><th scope="col">開始時間</th><th scope="col">考試科目／自習</th></tr></thead><tbody>{#each labels as label, i}<tr class:rest={i === 4}><th scope="row">{label}</th><td>{times[i] || '未設定'}</td><td>{subjects[i] || (i === 4 ? '午休' : '未安排')}</td></tr>{/each}</tbody></table>
      </div>
      <aside class="notes-panel" aria-labelledby="exam-notes-display-title">
        <h3 id="exam-notes-display-title">注意事項</h3>
        {#if notes.trim()}
          <p class="notes-content">{notes}</p>
        {:else}
          <p class="notes-empty">尚無注意事項</p>
        {/if}
      </aside>
    </div>
  {:else}
    {#key date}
      <form use:draftGuard={{ value: draft, ready, save }} on:submit|preventDefault={() => { save().catch(() => {}); }}>
        <fieldset class="attendance">
          <legend>全日出席人數</legend>
          <div class="attendance-counts">
            <label for="exam-expected">應到（人）<input id="exam-expected" name="expected" type="number" min="0" step="1" bind:value={expected} placeholder="尚未填寫" /></label>
            <label for="exam-actual">實到（人）<input id="exam-actual" name="actual" type="number" min="0" step="1" bind:value={actual} placeholder="尚未填寫" /></label>
            <p>未到：{absent ?? '—'} 人</p>
            <button type="button" class="btn-outline btn-sm add-absent-btn" on:click={addAbsent}><Plus size={14} /> 新增未到</button>
          </div>
          {#if absents.length > 0}
            <div class="absent-editor-list">
              {#each absents as entry, i}
                <div class="absent-editor-row">
                  <label for={'exam-absent-seat-' + i}>座號</label>
                  <input id={'exam-absent-seat-' + i} name={'absent-seat-' + i} class="seat-input" type="text" inputmode="numeric" list="exam-seats" bind:value={entry.seat} placeholder="座號" />
                  <label for={'exam-absent-reason-' + i}>原因</label>
                  <input id={'exam-absent-reason-' + i} name={'absent-reason-' + i} class="reason-input" type="text" list="exam-absent-reasons" bind:value={entry.reason} placeholder="例：病假、事假" />
                  <button type="button" class="btn-outline remove-absent-btn" aria-label={'刪除第 ' + (i + 1) + ' 筆未到紀錄'} on:click={() => removeAbsent(i)}><Trash2 size={16} /></button>
                </div>
              {/each}
            </div>
          {:else if absent != null && absent > 0}
            <p class="description absent-hint">可點擊「新增未到」填寫未到座號與原因。</p>
          {/if}
        </fieldset>
        <datalist id="exam-seats">{#each students as s}<option value={String(s.seat_number)}>{s.seat_number}號 {s.name}</option>{/each}</datalist>
        <datalist id="exam-absent-reasons"><option value="病假" /><option value="事假" /><option value="公假" /><option value="喪假" /><option value="遲到" /></datalist>
        <table><caption class="sr-only">期中考時間表設定</caption><thead><tr><th scope="col">節次</th><th scope="col">開始時間</th><th scope="col">考試科目／自習</th></tr></thead><tbody>
          {#each labels as label, i}<tr class:rest={i === 4}><th scope="row"><label for={'exam-subject-' + i}>{label}</label></th><td>{times[i] || '未設定'}</td><td><input id={'exam-subject-' + i} type="text" list="exam-subjects" bind:value={subjects[i]} placeholder={i === 4 ? '午休' : '輸入科目或選擇自習'} /></td></tr>{/each}
        </tbody></table>
        <datalist id="exam-subjects"><option value="自習" /><option value="國語" /><option value="數學" /><option value="英語" /><option value="自然" /><option value="社會" /></datalist>
        <section class="notes-editor">
          <label for="exam-notes">注意事項</label>
          <p class="description field-help" id="exam-notes-help">可輸入考試規則、作答提醒或交卷方式（支援換行），會顯示在期中考獨立展示畫面中。</p>
          <textarea id="exam-notes" rows="4" bind:value={notes} aria-describedby="exam-notes-help" placeholder={'例如：\n1. 請將課本與文具收進抽屜\n2. 作答完畢請反蓋考卷並安靜檢查'}></textarea>
        </section>
        <div class="save-bar"><span class="description">{$dirty ? '有尚未儲存的修改' : '內容已儲存'}</span><button class="btn-primary" type="submit" disabled={$saving || !$dirty}><Save size={16} /> 儲存期中考</button></div>
      </form>
    {/key}
  {/if}
</div>

<style>
  .exam-page { overflow-y: auto; }
  .heading, .save-bar, .date-picker, .attendance-counts, .attendance-summary { display: flex; align-items: center; gap: 16px; flex-wrap: wrap; }
  .attendance { display: flex; flex-direction: column; gap: 12px; border: 0; border-top: 1px solid var(--border); padding: var(--page-gap) 0; margin: 0; }
  legend { font-weight: 600; padding-right: 12px; }
  .attendance-counts label { display: flex; align-items: center; gap: 12px; }
  .attendance-counts input { width: 140px; }
  .add-absent-btn { margin-inline-start: auto; }
  .absent-hint { font-size: calc(var(--ui-font, 14px) * 13 / 14); }
  .absent-editor-list { display: flex; flex-direction: column; gap: 8px; }
  .absent-editor-row {
    display: grid;
    grid-template-columns: auto minmax(90px, 120px) auto minmax(0, 1fr) auto;
    align-items: center;
    gap: 8px 10px;
  }
  .absent-editor-row label { font-size: calc(var(--ui-font, 14px) * 14 / 14); color: var(--text-secondary); white-space: nowrap; }
  .seat-input, .reason-input { width: 100%; }
  .remove-absent-btn { padding: 8px; justify-content: center; }
  .presentation .attendance { gap: clamp(8px, 1.2vh, 14px); padding: 8px 0 clamp(10px, 1.6vh, 20px); }
  .presentation .attendance-summary { width: 100%; justify-content: space-around; gap: 8px 24px; }
  .absent-display {
    display: flex;
    align-items: center;
    justify-content: center;
    flex-wrap: wrap;
    gap: 8px 14px;
    padding-block-start: 4px;
  }
  .absent-display-label {
    font-size: 0.72em;
    font-weight: 600;
    color: var(--text-secondary);
  }
  .absent-list {
    list-style: none;
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 8px 12px;
  }
  .absent-chip {
    display: inline-flex;
    align-items: baseline;
    gap: 2px;
    background: #fef2f2;
    color: #991b1b;
    border: 1px solid #fecaca;
    border-radius: 999px;
    padding: 0.2em 0.7em;
    font-size: 0.8em;
    line-height: 1.3;
  }
  .absent-seat { font-weight: 700; }
  .absent-reason { font-weight: 500; }
  .heading, .save-bar { justify-content: space-between; }
  .heading { margin-bottom: 20px; }
  .heading .page-title { margin-bottom: 4px; }
  .description { color: var(--text-secondary); }
  .date-picker { margin-bottom: var(--page-gap); }
  button { display: inline-flex; align-items: center; gap: 8px; min-height: 36px; }
  button:disabled { opacity: .45; cursor: default; }
  input, textarea { font: inherit; color: var(--text-primary); background: var(--bg-secondary); border: 1px solid var(--border); border-radius: 8px; padding: 10px 12px; min-width: 0; }
  input::placeholder, textarea::placeholder { color: var(--text-secondary); }
  input:focus-visible, textarea:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
  .notes-editor { padding-block-start: var(--page-gap); }
  .notes-editor label { display: block; font-weight: 600; margin-block-end: 6px; }
  .field-help { margin-block-end: 10px; font-size: calc(var(--ui-font, 14px) * 14 / 14); }
  .notes-editor textarea { display: block; inline-size: 100%; resize: vertical; line-height: 1.6; }
  .exam-page.presentation {
    display: flex;
    flex-direction: column;
    min-height: 0;
  }
  .exam-page.presentation > .heading,
  .exam-page.presentation > .attendance,
  .exam-page.presentation > .error {
    flex-shrink: 0;
  }
  .presentation-grid {
    flex: 1 1 0%;
    min-height: 440px;
    display: grid;
    grid-template-columns: minmax(0, 1.15fr) minmax(0, 0.85fr);
    grid-template-rows: minmax(0, 1fr);
    gap: clamp(16px, 2vw, 32px);
    align-items: stretch;
  }
  .schedule-panel {
    min-inline-size: 0;
    min-block-size: 0;
    height: 100%;
    container: schedule / size;
    background: var(--bg-secondary);
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow);
    overflow-y: auto;
    overscroll-behavior: contain;
  }
  .notes-panel {
    min-inline-size: 0;
    min-block-size: 0;
    display: flex;
    flex-direction: column;
    gap: clamp(10px, 1.4vh, 18px);
    background: var(--bg-secondary);
    border: 1px solid var(--border);
    border-inline-start: 5px solid var(--warning);
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow);
    padding: clamp(16px, 2.2vh, 28px) clamp(18px, 2vw, 30px);
    overflow-y: auto;
    overscroll-behavior: contain;
  }
  .notes-panel h3 {
    font-size: clamp(20px, min(2.4vw, 3.2vh), 36px);
    font-weight: 700;
    color: var(--text-primary);
    padding-block-end: clamp(8px, 1vh, 14px);
    border-bottom: 1px solid var(--border);
  }
  .notes-content {
    font-size: clamp(18px, min(2.2vw, 3vh), 34px);
    line-height: 1.6;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
    color: var(--text-primary);
  }
  .notes-empty {
    color: var(--text-secondary);
    font-size: 0.8em;
  }
  table { width: 100%; table-layout:fixed; border-collapse: collapse; font-variant-numeric: tabular-nums; }
  th, td { overflow-wrap:anywhere; text-align: left; padding: 12px 16px; border-bottom: 1px solid var(--border); }
  thead { background: var(--bg-secondary); color: var(--text-secondary); }
  td input { width: 100%; }
  .rest { background: var(--bg-secondary); }
  .save-bar { padding: 20px 0; }
  .error { color: var(--danger); margin-bottom: 16px; }
  .sr-only { position: absolute; width: 1px; height: 1px; padding: 0; overflow: hidden; clip-path: inset(50%); white-space: nowrap; }
  .presentation { font-size: clamp(16px, min(2.4vw, 3vh), 36px); }
  .presentation strong { font-size: 1.5em; }
  .schedule-panel table {
    height: 100%;
    font-size: clamp(1.4rem, 0.5rem + min(2vw, 3dvh), 3.5rem);
  }
  .schedule-panel thead {
    height: 1px;
    background: var(--bg-primary);
  }
  .schedule-panel th,
  .schedule-panel td {
    padding: clamp(8px, 1.4dvh, 22px) clamp(12px, 1.6dvw, 28px);
    vertical-align: middle;
  }
  .schedule-panel thead th {
    font-size: 0.72em;
    font-weight: 600;
    color: var(--text-secondary);
    border-bottom: 2px solid var(--border);
    padding-block: clamp(8px, 1dvh, 18px);
  }
  .schedule-panel tbody th {
    font-size: 1em;
    font-weight: 700;
    color: var(--text-primary);
  }
  .schedule-panel tbody tr.rest {
    background: #f1f5f9;
  }
  .schedule-panel tbody tr:last-child th,
  .schedule-panel tbody tr:last-child td {
    border-bottom: none;
  }
  .schedule-panel tbody tr:hover th,
  .schedule-panel tbody tr:hover td {
    background: transparent;
  }
  @supports (font-size: 1cqb) {
    .schedule-panel table {
      font-size: clamp(1.4rem, 0.5rem + min(2.6cqi, 3.8cqb), 3.5rem);
    }
    .schedule-panel th,
    .schedule-panel td {
      padding: clamp(8px, 1.6cqb, 24px) clamp(12px, 2.2cqi, 32px);
    }
    .schedule-panel thead th {
      padding-block: clamp(8px, 1.2cqb, 18px);
    }
  }
  .presentation td:last-child { font-weight: 600; overflow-wrap: anywhere; }
  @container workspace (max-width: 820px) {
    .presentation-grid {
      flex: none;
      min-height: auto;
      grid-template-columns: minmax(0, 1fr);
      grid-template-rows: auto auto;
    }
    .schedule-panel {
      height: auto;
      container-type: inline-size;
    }
    .schedule-panel table {
      height: auto;
    }
  }
  @container workspace (max-width: 620px) {
    th, td { padding: 10px 6px; }
    .attendance-counts label { width: 100%; justify-content: space-between; }
    .attendance-counts input { flex: 1; max-width: 200px; }
    .absent-editor-row { grid-template-columns: auto minmax(0, 1fr) auto; }
    .absent-editor-row .reason-input { grid-column: 2; }
    .remove-absent-btn { grid-column: 3; grid-row: 1 / span 2; }
  }
  th:first-child { width:20%; }
  th:nth-child(2) { width:25%; }
  .presentation .page-title { font-size:clamp(24px,min(3vw,4vh),44px); }
  @media(max-height:700px) {
    th, td { padding:6px 10px; }
    input { padding:6px 8px; }
    .attendance { gap:10px; }
  }
  @media(max-width:520px) {
    th, td { padding:8px 4px; }
    .attendance-counts label { width:100%; justify-content:space-between; }
    .attendance-counts input { flex:1; max-width:160px; }
    .absent-editor-row { grid-template-columns: auto minmax(0, 1fr) auto; }
    .absent-editor-row .reason-input { grid-column: 2; }
    .remove-absent-btn { grid-column: 3; grid-row: 1 / span 2; }
  }
</style>
