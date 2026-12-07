<script lang="ts">
  import { onMount, onDestroy } from 'svelte';
  import StudentPicker from '../components/StudentPicker.svelte';
  import HistoryNav from '../components/HistoryNav.svelte';
  import Clock from '../components/Clock.svelte';
  import { GetDailyOverview, GetDailyDates, SaveDailyAssignments } from '../../../wailsjs/go/main/App';
  import {
    RotateCcw,
    PartyPopper,
    BookOpen,
    Brush,
    UtensilsCrossed,
    ClipboardCheck,
    Bell,
    NotebookPen,
    Monitor,
    ArrowLeftRight,
  } from 'lucide-svelte';

  export let presentation = false;
  export let selectedDate = '';
  export let onDateChange: (value: string) => void = () => {};
  export let onDisplay: () => void = () => {};
  export let onNavigate: (page: string) => void = () => {};

  let dates: string[] = [];
  let date = '';
  let today = '';
  let error = '';
  let reviewFromYesterday = '';
  let contactItems: string[] = [];
  let busy = false;
  let touchX = 0;
  let touchY = 0;
  $: historical = date !== today;
  const periodLabels = ['1', '2', '3', '4', '午休', '5', '6', '7'];

  let displayDate = '';
  let isWorkday = false;
  let dutyStudents: any[] = [];
  let lunchAssignments: any[] = [];
  let loading = true;

  let dutyModified = false;
  let lunchModified = false;

  let allStudents: any[] = [];
  let showPicker = false;
  let pickerCallback: ((s: any) => void) | null = null;

  let todayClasses: { period: string; subject: string; idx: number; time: string }[] = [];
  let currentPeriod = -1;
  let periodTimes: string[] = [];
  let clockInterval: ReturnType<typeof setInterval>;
  let missingHomework: { subject: string; students: number[]; note: string }[] = [];

  $: currentClass = todayClasses.find((c) => c.idx === currentPeriod) || null;
  $: canEditToday = !historical && !presentation && !busy;

  export async function refresh() {
    loading = true;
    try {
      error = '';
      const record = await GetDailyOverview(date);
      const result = record.duty;
      displayDate = result.displayDate || date;
      isWorkday = result.isWorkday;
      dutyStudents = result.dutyStudents || [];
      lunchAssignments = result.lunchAssignments || [];
      dutyModified = record.manual_duty;
      lunchModified = record.manual_lunch;
      allStudents = record.students || [];
      periodTimes = record.period_times || [];
      missingHomework = record.missing_homework || [];
      reviewFromYesterday = record.review_from_yesterday || '';
      contactItems = record.contact_items || [];
      const tt = record.timetable;
      const dow = new Date(date + 'T12:00:00').getDay();
      todayClasses = [];
      if (dow >= 1 && dow <= 5 && tt) {
        const dayClasses = tt[dow - 1] || [];
        for (let i = 0; i < dayClasses.length; i++) {
          const time = periodTimes[i] || '';
          if (i === 4) {
            todayClasses.push({ period: '午休', subject: dayClasses[i] || '午休', idx: i, time });
          } else if (dayClasses[i]) {
            todayClasses.push({ period: periodLabels[i], subject: dayClasses[i], idx: i, time });
          }
        }
      }
      updateCurrentPeriod();
    } catch (e: any) {
      error = String(e?.message || e);
      displayDate = date;
      isWorkday = false;
      reviewFromYesterday = '';
      dutyModified = false;
      lunchModified = false;
    }
    loading = false;
  }

  function updateCurrentPeriod() {
    const now = new Date();
    const nowMin = now.getHours() * 60 + now.getMinutes();
    currentPeriod = -1;
    if (date !== today) return;
    for (let i = periodTimes.length - 1; i >= 0; i--) {
      if (!periodTimes[i]) continue;
      const [h, m] = periodTimes[i].split(':').map(Number);
      if (nowMin >= h * 60 + m) {
        currentPeriod = i;
        break;
      }
    }
  }

  function openPicker(cb: (s: any) => void) {
    pickerCallback = cb;
    showPicker = true;
  }
  function closePicker() {
    showPicker = false;
    pickerCallback = null;
  }
  async function persist(duty: any[], lunch: any[], reset = false) {
    busy = true;
    try {
      await SaveDailyAssignments(date, duty, lunch, reset);
      await refresh();
      closePicker();
    } catch (e) {
      error = `儲存失敗：${e}`;
    } finally {
      busy = false;
    }
  }
  function replaceDuty(index: number) {
    if (!canEditToday) return;
    openPicker((student) => {
      const next = [...dutyStudents];
      next[index] = student;
      persist(next, lunchAssignments);
    });
  }
  function replaceLunch(index: number) {
    if (!canEditToday) return;
    openPicker((student) => {
      const next = [...lunchAssignments];
      next[index] = { ...next[index], student };
      persist(dutyStudents, next);
    });
  }
  async function changeDate(next: string) {
    date = next;
    selectedDate = next;
    onDateChange(next);
    closePicker();
    await refresh();
  }
  function swipe(e: TouchEvent) {
    const dx = e.changedTouches[0].clientX - touchX;
    const dy = e.changedTouches[0].clientY - touchY;
    if (busy || loading || Math.abs(dx) < 80 || Math.abs(dx) < Math.abs(dy) * 1.5) return;
    const next = dates.indexOf(date) + (dx > 0 ? 1 : -1);
    if (dates[next]) changeDate(dates[next]);
  }
  let checking = false;
  async function tick() {
    updateCurrentPeriod();
    if (checking) return;
    checking = true;
    try {
      const next = await GetDailyDates();
      if (next[0] !== today) {
        const wasToday = date === today;
        dates = next;
        today = next[0];
        if (wasToday || !dates.includes(date)) await changeDate(today);
      }
    } finally {
      checking = false;
    }
  }
  onMount(() => {
    (async () => {
      try {
        dates = await GetDailyDates();
        today = dates[0];
        await changeDate(dates.includes(selectedDate) ? selectedDate : today);
      } catch (e) {
        error = String(e);
        loading = false;
      }
    })();
    clockInterval = setInterval(() => {
      tick().catch(() => {});
    }, 1000);
  });

  onDestroy(() => clearInterval(clockInterval));
</script>

{#if showPicker}
  <StudentPicker students={allStudents} onPick={(s) => pickerCallback && pickerCallback(s)} onClose={closePicker} />
{/if}

<div
  class="page home-page"
  class:presentation
  on:touchstart={(e) => {
    touchX = e.touches[0].clientX;
    touchY = e.touches[0].clientY;
  }}
  on:touchend={swipe}
>
  {#if presentation}
    <div class="pres-context-strip">
      <div class="pres-date-group">
        <span class="pres-date-text">{displayDate}</span>
        {#if historical}
          <span class="badge badge-muted">歷史快照・唯讀</span>
        {/if}
        {#if currentClass && !historical}
          <span class="live-period-pill">
            <span class="live-dot" aria-hidden="true"></span>
            目前：{currentClass.period === '午休' ? '午休時間' : `第 ${currentClass.period} 節 ${currentClass.subject}`}
          </span>
        {/if}
      </div>
      <HistoryNav {dates} {date} busy={busy || loading} compact onChange={changeDate} />
    </div>
  {:else}
    <header class="workspace-header">
      <div class="header-left">
        <div class="title-row">
          <h2 class="page-title">{historical ? '歷史總覽' : '今日總覽'}</h2>
          <span class="date-pill">{displayDate}</span>
          {#if historical}
            <span class="badge badge-muted">歷史快照・唯讀</span>
          {/if}
        </div>
        <div class="header-subrow">
          <HistoryNav {dates} {date} busy={busy || loading} compact onChange={changeDate} />
          {#if currentClass && !historical}
            <span class="live-period-pill">
              <span class="live-dot" aria-hidden="true"></span>
              現在：{currentClass.period === '午休' ? '午休' : `第 ${currentClass.period} 節 ${currentClass.subject}`}
            </span>
          {/if}
        </div>
      </div>

      <div class="header-right">
        {#if !historical && (dutyModified || lunchModified)}
          <button
            type="button"
            class="btn-outline btn-sm"
            disabled={busy}
            on:click={() => persist([], [], true)}
            title="恢復系統自動排程"
          >
            <RotateCcw size={14} /> 重設排程
          </button>
        {/if}
        <Clock />
        <button type="button" class="btn-primary display-launch-btn" on:click={onDisplay}>
          <Monitor size={16} />
          <span>白板展示</span>
        </button>
      </div>
    </header>
  {/if}

  {#if error}
    <p class="error-message" role="alert">{error}</p>
  {/if}

  {#if loading}
    <div class="empty-state">載入今日班級資料中…</div>
  {:else if error && !isWorkday}
    <div class="empty-state">此日期沒有可顯示的資料</div>
  {:else if !isWorkday}
    <div class="holiday-layout">
      <div class="card rest-card">
        <span class="rest-icon"><PartyPopper size={48} /></span>
        <h3>今日休息</h3>
        <p>今天是週末或假期，無需安排值日與抬餐</p>
      </div>
      {#if reviewFromYesterday || contactItems.length > 0}
        <div class="holiday-notices">
          {#if reviewFromYesterday}
            <section class="card review-card has-content" aria-labelledby="scheduled-review-title">
              <div class="section-header">
                <span class="icon-badge review"><Bell size={18} /></span>
                <h3 id="scheduled-review-title" class="section-title">今日複習考</h3>
              </div>
              <p class="review-content">{reviewFromYesterday}</p>
            </section>
          {/if}
          {#if contactItems.length > 0}
            <section class="card contact-card" aria-labelledby="daily-homework-title">
              <div class="section-header">
                <span class="icon-badge accent"><NotebookPen size={18} /></span>
                <h3 id="daily-homework-title" class="section-title">今日作業與提醒</h3>
              </div>
              <ol class="notice-list">
                {#each contactItems as item, idx}
                  <li>
                    <span class="notice-num">{idx + 1}</span>
                    <span class="notice-text">{item}</span>
                  </li>
                {/each}
              </ol>
            </section>
          {/if}
        </div>
      {/if}
    </div>
  {:else}
    <div class="bento-grid" class:has-missing={missingHomework.length > 0}>
      <!-- Column 1: Timetable -->
      <section class="card bento-timetable" aria-label="今日課表">
        <div class="section-header">
          <span class="icon-badge timetable"><BookOpen size={18} /></span>
          <h3 class="section-title">今日課表</h3>
        </div>
        {#if todayClasses.length > 0}
          <div class="class-list">
            {#each todayClasses as cls}
              <div
                class="class-row"
                class:active={cls.idx === currentPeriod}
                class:rest={cls.idx === 4}
                class:passed={currentPeriod > cls.idx && !historical}
              >
                <span class="period-num">{cls.period}</span>
                {#if cls.time}
                  <span class="period-time">{cls.time}</span>
                {/if}
                <span class="subject">{cls.subject}</span>
                {#if cls.idx === currentPeriod}
                  <span class="now-tag">進行中</span>
                {/if}
              </div>
            {/each}
          </div>
        {:else}
          <p class="no-data">今日無課程</p>
        {/if}
      </section>

      <!-- Column 2: Review & Daily Homework / Contact Book -->
      <div class="bento-notices">
        <section
          class="card review-card"
          class:has-content={Boolean(reviewFromYesterday)}
          aria-labelledby="scheduled-review-title"
        >
          <div class="section-header">
            <span class="icon-badge review"><Bell size={18} /></span>
            <h3 id="scheduled-review-title" class="section-title">今日複習考</h3>
          </div>
          {#if reviewFromYesterday}
            <p class="review-content">{reviewFromYesterday}</p>
          {:else}
            <p class="no-data">今日無複習考提醒</p>
          {/if}
        </section>

        <section class="card contact-card" aria-labelledby="daily-homework-title">
          <div class="section-header">
            <span class="icon-badge accent"><NotebookPen size={18} /></span>
            <h3 id="daily-homework-title" class="section-title">今日作業與提醒</h3>
            {#if !presentation && !historical}
              <button
                type="button"
                class="btn-ghost btn-sm header-link-btn"
                on:click={() => onNavigate('contactBook')}
              >
                編輯聯絡簿
              </button>
            {/if}
          </div>
          {#if contactItems.length}
            <ol class="notice-list">
              {#each contactItems as item, idx}
                <li>
                  <span class="notice-num">{idx + 1}</span>
                  <span class="notice-text">{item}</span>
                </li>
              {/each}
            </ol>
          {:else}
            <div class="empty-inline">
              <p class="no-data">尚無作業與提醒</p>
              {#if !presentation && !historical}
                <button
                  type="button"
                  class="btn-outline btn-sm"
                  on:click={() => onNavigate('contactBook')}
                >
                  前往聯絡簿新增
                </button>
              {/if}
            </div>
          {/if}
        </section>
      </div>

      <!-- Column 3: Duty, Lunch & Missing Homework -->
      <div class="bento-tasks">
        <section class="card task-card duty-card" aria-label="今日值日生">
          <div class="section-header">
            <span class="icon-badge duty"><Brush size={18} /></span>
            <h3 class="section-title">值日生</h3>
            {#if dutyModified}
              <span class="badge badge-accent">已調整</span>
            {/if}
            {#if canEditToday}
              <span class="edit-hint">點擊可替換</span>
            {/if}
          </div>
          {#if dutyStudents && dutyStudents.length > 0}
            <div class="duty-grid">
              {#each dutyStudents as student, i}
                <button
                  type="button"
                  class="student-chip"
                  class:interactive={canEditToday}
                  disabled={!canEditToday}
                  title={canEditToday ? '點擊替換值日生' : undefined}
                  on:click={() => replaceDuty(i)}
                >
                  <span class="seat">{student.seat_number}號</span>
                  <span class="name">{student.name}</span>
                  {#if canEditToday}
                    <span class="swap-icon" aria-hidden="true"><ArrowLeftRight size={14} /></span>
                  {/if}
                </button>
              {/each}
            </div>
          {:else}
            <p class="no-data">今日無值日</p>
          {/if}
        </section>

        <section class="card task-card lunch-card" aria-label="今日抬餐">
          <div class="section-header">
            <span class="icon-badge lunch"><UtensilsCrossed size={18} /></span>
            <h3 class="section-title">抬餐分配</h3>
            {#if lunchModified}
              <span class="badge badge-accent">已調整</span>
            {/if}
            {#if canEditToday}
              <span class="edit-hint">點擊可替換</span>
            {/if}
          </div>
          {#if lunchAssignments && lunchAssignments.length > 0}
            <div class="lunch-list">
              {#each lunchAssignments as a, i}
                <button
                  type="button"
                  class="lunch-row"
                  class:interactive={canEditToday}
                  disabled={!canEditToday}
                  title={canEditToday ? '點擊替換抬餐人員' : undefined}
                  on:click={() => replaceLunch(i)}
                >
                  <span class="lunch-student">
                    <span class="lunch-seat">{a.student.seat_number}號</span>
                    <span class="student-name">{a.student.name}</span>
                  </span>
                  <span class="bucket-tag">{a.bucket}</span>
                </button>
              {/each}
            </div>
          {:else}
            <p class="no-data">今日無抬餐</p>
          {/if}
        </section>

        {#if missingHomework.length > 0}
          <section class="card task-card homework-card" aria-label="作業未交">
            <div class="section-header">
              <span class="icon-badge homework"><ClipboardCheck size={18} /></span>
              <h3 class="section-title">作業未交</h3>
              {#if !presentation && !historical}
                <button
                  type="button"
                  class="btn-ghost btn-sm header-link-btn"
                  on:click={() => onNavigate('missingHomework')}
                >
                  管理
                </button>
              {/if}
            </div>
            <div class="homework-list">
              {#each missingHomework as hw}
                <div class="homework-item">
                  <div class="hw-head">
                    <span class="hw-subject">{hw.subject}</span>
                    {#if hw.note}
                      <span class="hw-note">{hw.note}</span>
                    {/if}
                  </div>
                  <div class="hw-chips">
                    {#each hw.students as seat}
                      <span class="hw-chip">{seat}號 {allStudents.find((s) => s.seat_number === seat)?.name || ''}</span>
                    {/each}
                  </div>
                </div>
              {/each}
            </div>
          </section>
        {/if}
      </div>
    </div>
  {/if}
</div>

<style>
  .home-page {
    display: flex;
    flex-direction: column;
    min-height: 0;
    min-width: 0;
    gap: clamp(10px, 1.4dvh, 18px);
  }

  .home-page.presentation {
    padding: 0;
    height: 100%;
    overflow: hidden;
    --ui-font: clamp(16px, 0.85rem + min(0.8dvw, 1.1dvh), 24px);
    font-size: var(--ui-font);
  }

  /* Workspace Header */
  .workspace-header {
    flex-shrink: 0;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 12px 20px;
  }
  .header-left {
    display: flex;
    flex-direction: column;
    gap: 8px;
    min-width: 0;
  }
  .title-row {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 10px;
  }
  .title-row .page-title {
    margin-bottom: 0;
  }
  .date-pill {
    font-size: calc(var(--ui-font, 14px) * 14 / 14);
    font-weight: 600;
    color: var(--text-secondary);
    background: var(--bg-subtle);
    padding: 3px 12px;
    border-radius: 999px;
    border: 1px solid var(--border);
  }
  .header-subrow {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 10px;
  }
  .header-right {
    display: flex;
    align-items: center;
    gap: 14px;
    flex-wrap: wrap;
  }
  .display-launch-btn {
    padding-inline: 16px;
  }

  /* Presentation compact context strip */
  .pres-context-strip {
    flex-shrink: 0;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 10px 16px;
    padding: 0 4px;
  }
  .pres-date-group {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
  }
  .pres-date-text {
    font-size: clamp(1.15rem, 0.85rem + min(0.9dvw, 1.2dvh), 1.95rem);
    font-weight: 800;
    color: var(--text-primary);
    letter-spacing: -0.01em;
  }

  .live-period-pill {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 4px 14px;
    border-radius: 999px;
    background: var(--timetable-bg);
    color: var(--timetable);
    border: 1px solid var(--timetable-border);
    font-weight: 700;
    font-size: calc(var(--ui-font, 14px) * 13 / 14);
  }
  .presentation .live-period-pill {
    font-size: clamp(0.95rem, 0.7rem + 0.5dvw, 1.4rem);
    padding: 5px 16px;
  }
  .live-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: var(--timetable);
    box-shadow: 0 0 0 3px rgba(21, 128, 61, 0.22);
  }

  .error-message {
    color: var(--danger);
    background: var(--danger-bg);
    border: 1px solid var(--danger-border);
    padding: 10px 14px;
    border-radius: var(--radius);
    font-weight: 600;
  }

  /* Holiday State */
  .holiday-layout {
    display: flex;
    flex-direction: column;
    gap: 16px;
    max-width: 960px;
    margin: auto;
    width: 100%;
  }
  .rest-card {
    text-align: center;
    padding: clamp(28px, 5dvh, 56px) 24px;
  }
  .rest-icon {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 72px;
    height: 72px;
    border-radius: 20px;
    background: var(--lunch-bg);
    color: var(--lunch);
    margin-bottom: 14px;
  }
  .rest-card h3 {
    font-size: clamp(1.3rem, 1rem + 1dvw, 2.2rem);
    margin-bottom: 6px;
  }
  .rest-card p {
    color: var(--text-secondary);
    font-size: clamp(1rem, 0.85rem + 0.4dvw, 1.35rem);
  }
  .holiday-notices {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 16px;
  }

  /* Bento Grid — Default stacked (narrow) */
  .bento-grid {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: clamp(12px, 1.4dvw, 22px);
    flex: 1;
    min-height: 0;
  }

  .bento-timetable,
  .bento-notices,
  .bento-tasks {
    min-width: 0;
    min-height: 0;
  }

  .bento-notices,
  .bento-tasks {
    display: flex;
    flex-direction: column;
    gap: clamp(10px, 1.3dvh, 18px);
  }

  /* Section Headers */
  .section-header {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: clamp(10px, 1.2dvh, 16px);
    flex-shrink: 0;
  }
  .section-title {
    font-size: calc(var(--ui-font, 14px) * 16 / 14);
    font-weight: 700;
    color: var(--text-primary);
  }
  .presentation .section-title {
    font-size: clamp(1.05rem, 0.8rem + 0.6dvw, 1.65rem);
  }
  .edit-hint {
    margin-inline-start: auto;
    font-size: calc(var(--ui-font, 14px) * 11.5 / 14);
    color: var(--text-secondary);
  }
  .header-link-btn {
    margin-inline-start: auto;
    color: var(--accent);
    font-weight: 600;
  }

  /* Timetable Card */
  .bento-timetable {
    display: flex;
    flex-direction: column;
  }
  .class-list {
    display: flex;
    flex-direction: column;
    gap: clamp(4px, 0.7dvh, 10px);
    flex: 1;
    min-height: 0;
  }
  .class-row {
    display: flex;
    align-items: center;
    gap: clamp(8px, 0.9dvw, 14px);
    padding: clamp(6px, 0.9dvh, 12px) clamp(10px, 1dvw, 16px);
    border-radius: 12px;
    border: 1px solid transparent;
    transition: background-color 0.2s ease, border-color 0.2s ease;
  }
  .class-row.rest {
    background: var(--bg-subtle);
  }
  .class-row.passed {
    opacity: 0.72;
  }
  .class-row.active {
    background: var(--timetable-bg);
    border-color: var(--timetable-border);
    opacity: 1;
    box-shadow: var(--shadow-sm);
  }
  .period-num {
    min-width: 2.3em;
    height: 2.3em;
    padding: 0 6px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    border-radius: 10px;
    background: var(--bg-subtle);
    color: var(--text-secondary);
    font-size: calc(var(--ui-font, 14px) * 12.5 / 14);
    font-weight: 800;
    flex-shrink: 0;
    font-variant-numeric: tabular-nums;
  }
  .class-row.rest .period-num {
    background: #e5e0d5;
  }
  .class-row.active .period-num {
    background: var(--timetable);
    color: #ffffff;
  }
  .period-time {
    font-size: calc(var(--ui-font, 14px) * 12.5 / 14);
    font-weight: 600;
    color: var(--text-secondary);
    font-variant-numeric: tabular-nums;
    flex-shrink: 0;
  }
  .subject {
    font-size: clamp(1rem, 0.85rem + min(0.75dvw, 1.1dvh), 1.85rem);
    font-weight: 700;
    color: var(--text-primary);
    flex: 1;
    min-width: 0;
    overflow-wrap: anywhere;
  }
  .presentation .subject {
    font-size: clamp(1.25rem, 0.85rem + min(1.15dvw, 1.8dvh), 2.35rem);
  }
  .presentation .period-time {
    font-size: clamp(0.9rem, 0.65rem + min(0.55dvw, 0.8dvh), 1.35rem);
  }
  .now-tag {
    font-size: calc(var(--ui-font, 14px) * 11 / 14);
    font-weight: 700;
    background: var(--timetable);
    color: #ffffff;
    padding: 3px 10px;
    border-radius: 999px;
    flex-shrink: 0;
  }

  /* Notices Column: Review + Daily Homework */
  .review-card {
    flex-shrink: 0;
  }
  .review-card.has-content {
    background: var(--review-bg);
    border-color: var(--review-border);
  }
  .review-content {
    font-size: clamp(1.05rem, 0.85rem + min(0.65dvw, 1dvh), 1.85rem);
    font-weight: 700;
    line-height: 1.5;
    color: #7c2d12;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
  }
  .presentation .review-content {
    font-size: clamp(1.3rem, 0.85rem + min(1.1dvw, 1.6dvh), 2.3rem);
  }

  .contact-card {
    flex: 1;
    min-height: 0;
    display: flex;
    flex-direction: column;
  }
  .notice-list {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: clamp(8px, 1.1dvh, 14px);
    flex: 1;
    min-height: 0;
    overflow-y: auto;
  }
  .notice-list li {
    display: flex;
    align-items: flex-start;
    gap: clamp(10px, 1dvw, 16px);
    padding: clamp(6px, 0.8dvh, 12px) 0;
    border-bottom: 1px dashed var(--border);
  }
  .notice-list li:last-child {
    border-bottom: none;
  }
  .notice-num {
    flex-shrink: 0;
    width: 1.75em;
    height: 1.75em;
    border-radius: 50%;
    background: var(--accent-soft);
    color: var(--accent);
    border: 1px solid var(--accent-border);
    font-weight: 800;
    font-size: 0.85em;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    margin-top: 0.12em;
    font-variant-numeric: tabular-nums;
  }
  .notice-text {
    font-size: clamp(1.05rem, 0.85rem + min(0.7dvw, 1.1dvh), 1.95rem);
    font-weight: 600;
    line-height: 1.5;
    color: var(--text-primary);
    white-space: pre-wrap;
    overflow-wrap: anywhere;
  }
  .presentation .notice-text {
    font-size: clamp(1.35rem, 0.9rem + min(1.15dvw, 1.85dvh), 2.55rem);
  }
  .empty-inline {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 10px;
  }

  /* Tasks Column: Duty, Lunch, Missing Homework */
  .task-card {
    flex-shrink: 0;
  }
  .duty-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(135px, 1fr));
    gap: clamp(8px, 0.9dvw, 12px);
  }
  .student-chip {
    display: flex;
    align-items: center;
    justify-content: flex-start;
    gap: 8px;
    background: var(--duty-bg);
    border: 1px solid var(--duty-border);
    border-radius: 12px;
    padding: clamp(9px, 1.1dvh, 14px) clamp(10px, 1dvw, 14px);
    min-height: 44px;
    width: 100%;
    text-align: left;
  }
  .student-chip.interactive:hover {
    background: #dbeafe;
    border-color: var(--duty);
  }
  .student-chip:disabled {
    opacity: 1;
    cursor: default;
  }
  .seat {
    font-size: 0.82em;
    color: var(--duty);
    font-weight: 800;
    background: #ffffff;
    padding: 2px 8px;
    border-radius: 999px;
    border: 1px solid var(--duty-border);
    font-variant-numeric: tabular-nums;
    flex-shrink: 0;
  }
  .name {
    font-size: clamp(1rem, 0.82rem + min(0.75dvw, 1.1dvh), 1.8rem);
    font-weight: 800;
    color: var(--text-primary);
    flex: 1;
    min-width: 0;
    overflow-wrap: anywhere;
  }
  .presentation .name {
    font-size: clamp(1.2rem, 0.85rem + min(1.05dvw, 1.55dvh), 2.15rem);
  }
  .swap-icon {
    color: var(--duty);
    opacity: 0.55;
    display: inline-flex;
    flex-shrink: 0;
  }
  .student-chip.interactive:hover .swap-icon {
    opacity: 1;
  }

  /* Lunch List */
  .lunch-list {
    display: flex;
    flex-direction: column;
    gap: clamp(5px, 0.65dvh, 9px);
  }
  .lunch-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    padding: clamp(7px, 0.85dvh, 12px) clamp(10px, 1dvw, 14px);
    min-height: 40px;
    background: var(--lunch-bg);
    border: 1px solid #fde68a;
    border-radius: 10px;
    width: 100%;
    text-align: left;
  }
  .lunch-row.interactive:hover {
    background: #fde68a;
    border-color: var(--lunch);
  }
  .lunch-row:disabled {
    opacity: 1;
    cursor: default;
  }
  .lunch-student {
    display: flex;
    align-items: baseline;
    gap: 8px;
    min-width: 0;
  }
  .lunch-seat {
    font-size: 0.84em;
    font-weight: 800;
    color: var(--lunch);
    font-variant-numeric: tabular-nums;
    flex-shrink: 0;
  }
  .student-name {
    font-size: clamp(0.95rem, 0.8rem + min(0.65dvw, 0.95dvh), 1.65rem);
    font-weight: 700;
    color: var(--text-primary);
    overflow-wrap: anywhere;
  }
  .presentation .student-name {
    font-size: clamp(1.12rem, 0.8rem + min(0.95dvw, 1.35dvh), 1.95rem);
  }
  .bucket-tag {
    background: #ffffff;
    color: #92400e;
    border: 1px solid var(--lunch-border);
    padding: 3px 11px;
    border-radius: 999px;
    font-size: 0.82em;
    font-weight: 800;
    flex-shrink: 0;
  }

  /* Missing Homework */
  .homework-card {
    background: var(--danger-bg);
    border-color: var(--danger-border);
    flex: 1 1 auto;
    min-height: 0;
    display: flex;
    flex-direction: column;
  }
  .homework-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
    overflow-y: auto;
    min-height: 0;
  }
  .homework-item {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }
  .hw-head {
    display: flex;
    align-items: baseline;
    gap: 8px;
    flex-wrap: wrap;
  }
  .hw-subject {
    font-size: 0.95em;
    font-weight: 800;
    color: #991b1b;
  }
  .hw-note {
    font-size: 0.82em;
    color: var(--text-secondary);
  }
  .hw-chips {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
  }
  .hw-chip {
    background: #ffffff;
    color: #991b1b;
    border: 1px solid var(--danger-border);
    padding: 3px 10px;
    border-radius: 8px;
    font-size: 0.86em;
    font-weight: 700;
    font-variant-numeric: tabular-nums;
  }

  .no-data {
    color: var(--text-secondary);
    font-size: calc(var(--ui-font, 14px) * 14 / 14);
  }

  /* Medium Desktop / 2-Column Layout */
  @container workspace (min-width: 780px) {
    .bento-grid {
      grid-template-columns: minmax(220px, 0.78fr) minmax(0, 1.35fr);
    }
    .bento-timetable {
      grid-row: span 2;
      align-self: start;
    }
    .home-page:not(.presentation) .bento-grid {
      flex: none;
    }
    .home-page:not(.presentation) .notice-list {
      overflow-y: visible;
    }
    .presentation .bento-timetable {
      align-self: stretch;
    }
    .bento-timetable .class-list {
      display: grid;
      grid-auto-rows: minmax(42px, 1fr);
    }
  }

  /* Ultra-Wide Interactive Whiteboard & Large Desktop — 3-Column Zero-Scroll Bento! */
  @container workspace (min-width: 1260px) {
    .home-page {
      height: 100%;
      overflow: hidden;
    }
    .bento-grid {
      grid-template-columns: minmax(260px, 0.82fr) minmax(360px, 1.35fr) minmax(310px, 1.05fr);
      overflow: hidden;
    }
    .bento-timetable {
      grid-row: auto;
      overflow: hidden;
    }
    .bento-timetable .class-list {
      display: grid;
      grid-auto-rows: minmax(0, 1fr);
      overflow: hidden;
    }
    .bento-notices {
      overflow: hidden;
    }
    .bento-tasks {
      overflow-y: auto;
      scrollbar-width: thin;
    }
    .presentation .bento-tasks {
      overflow: hidden;
      justify-content: flex-start;
    }
    .presentation .lunch-card {
      flex: 1 1 auto;
      display: flex;
      flex-direction: column;
      min-height: 0;
    }
    .presentation .lunch-list {
      flex: 1;
      display: grid;
      grid-auto-rows: minmax(0, 1fr);
    }
    .presentation .bento-grid.has-missing .lunch-card {
      flex: 0 1 auto;
    }
    .presentation .bento-grid.has-missing .lunch-list {
      display: flex;
    }
  }

  /* Ultra-wide 21:9 / 32:9 / 4K breathing room & bolder whiteboard legibility */
  @container workspace (min-width: 1900px) {
    .bento-grid {
      grid-template-columns: minmax(340px, 0.82fr) minmax(560px, 1.42fr) minmax(440px, 1.06fr);
      gap: clamp(18px, 1.5dvw, 28px);
    }
    .presentation .card {
      padding: clamp(20px, 1.8dvh, 32px) clamp(22px, 1.8dvw, 34px);
      border-radius: var(--radius-xl);
    }
  }

  @container workspace (min-width: 2200px) {
    .home-page.presentation {
      --ui-font: clamp(20px, 0.9rem + min(0.75dvw, 1.2dvh), 32px);
    }
    .presentation .subject {
      font-size: clamp(1.8rem, 1rem + min(1.25dvw, 2.2dvh), 3.4rem);
    }
    .presentation .period-time {
      font-size: clamp(1.15rem, 0.8rem + min(0.55dvw, 0.9dvh), 1.8rem);
    }
    .presentation .review-content {
      font-size: clamp(1.75rem, 1rem + min(1.15dvw, 1.9dvh), 3.2rem);
    }
    .presentation .notice-text {
      font-size: clamp(1.85rem, 1.05rem + min(1.3dvw, 2.1dvh), 3.5rem);
    }
    .presentation .name {
      font-size: clamp(1.65rem, 0.95rem + min(1.1dvw, 1.8dvh), 2.9rem);
    }
    .presentation .student-name {
      font-size: clamp(1.5rem, 0.9rem + min(1dvw, 1.6dvh), 2.6rem);
    }
    .presentation .hw-chip,
    .presentation .hw-subject {
      font-size: clamp(1.15rem, 0.75rem + min(0.65dvw, 1.1dvh), 1.95rem);
    }
    .presentation .section-title {
      font-size: clamp(1.45rem, 0.9rem + min(0.75dvw, 1.2dvh), 2.3rem);
    }
  }

  /* Presentation mode on medium 16:9 screens (e.g. 1080-1259px) stays clean and scrollable inside panels */
  .presentation .bento-timetable .class-list {
    display: grid;
    grid-auto-rows: minmax(0, 1fr);
  }
</style>
