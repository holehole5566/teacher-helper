<script lang="ts">
  import { onMount, onDestroy } from 'svelte';
  import StudentPicker from '../components/StudentPicker.svelte';
  import { GetTodayDuty, GetStudents, GetTimetable, GetSettings, GetMissingHomework, ReportError } from '../../../wailsjs/go/main/App';
  import { RotateCcw, PartyPopper, BookOpen, Brush, UtensilsCrossed, FileText, ArrowLeftRight, Monitor, Clock } from 'lucide-svelte';

  export let onOpenDisplay: () => void = () => {};

  const periodLabels = ['第1節', '第2節', '第3節', '第4節', '午休', '第5節', '第6節', '第7節'];
  const periodShort = ['1', '2', '3', '4', '午', '5', '6', '7'];

  let displayDate = '';
  let isWorkday = false;
  let dutyStudents: any[] = [];
  let lunchAssignments: any[] = [];
  let loading = true;

  let origDuty: any[] = [];
  let origLunch: any[] = [];
  let dutyModified = false;
  let lunchModified = false;

  let allStudents: any[] = [];
  let showPicker = false;
  let pickerCallback: ((s: any) => void) | null = null;

  let todayClasses: { period: string; shortLabel: string; subject: string; idx: number; time: string }[] = [];
  let currentPeriod = -1;
  let periodTimes: string[] = [];
  let clockStr = '';
  let clockInterval: ReturnType<typeof setInterval>;
  let missingHomework: { subject: string; students: number[]; note: string }[] = [];

  export async function refresh() {
    loading = true;
    try {
      const [result, studentsData, settings, tt, hwData] = await Promise.all([
        GetTodayDuty(),
        GetStudents(),
        GetSettings(),
        GetTimetable(),
        GetMissingHomework()
      ]);
      displayDate = result.displayDate || '';
      isWorkday = result.isWorkday || false;
      origDuty = result.dutyStudents || [];
      origLunch = result.lunchAssignments || [];
      dutyStudents = [...origDuty];
      lunchAssignments = origLunch.map((a: any) => ({ ...a }));
      dutyModified = false;
      lunchModified = false;
      allStudents = studentsData || [];
      periodTimes = settings.period_times || [];

      const dow = new Date().getDay();
      todayClasses = [];
      if (dow >= 1 && dow <= 5 && tt) {
        const dayClasses = tt[dow - 1] || [];
        for (let i = 0; i < dayClasses.length; i++) {
          if (i === 4) {
            todayClasses.push({
              period: '午休',
              shortLabel: '午',
              subject: dayClasses[i] || '午休時間',
              idx: i,
              time: periodTimes[i] || ''
            });
          } else if (dayClasses[i]) {
            todayClasses.push({
              period: periodLabels[i],
              shortLabel: periodShort[i],
              subject: dayClasses[i],
              idx: i,
              time: periodTimes[i] || ''
            });
          }
        }
      }
      updateCurrentPeriod();
      missingHomework = hwData || [];
    } catch (e: any) {
      ReportError(`首頁資料載入失敗：${e?.message || e}`);
    }
    loading = false;
  }

  function updateCurrentPeriod() {
    const now = new Date();
    const hh = String(now.getHours()).padStart(2, '0');
    const mm = String(now.getMinutes()).padStart(2, '0');
    clockStr = `${hh}:${mm}`;

    const nowMin = now.getHours() * 60 + now.getMinutes();
    currentPeriod = -1;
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
  function replaceDuty(index: number) {
    openPicker((s) => {
      dutyStudents[index] = s;
      dutyStudents = dutyStudents;
      dutyModified = true;
      closePicker();
    });
  }
  function replaceLunch(index: number) {
    openPicker((s) => {
      lunchAssignments[index] = { ...lunchAssignments[index], student: s };
      lunchAssignments = lunchAssignments;
      lunchModified = true;
      closePicker();
    });
  }
  function resetAll() {
    dutyStudents = [...origDuty];
    lunchAssignments = origLunch.map((a: any) => ({ ...a }));
    dutyModified = false;
    lunchModified = false;
  }

  onMount(() => {
    updateCurrentPeriod();
    refresh();
    clockInterval = setInterval(updateCurrentPeriod, 1000);
  });

  onDestroy(() => clearInterval(clockInterval));
</script>

{#if showPicker}
  <StudentPicker students={allStudents} onPick={(s) => pickerCallback && pickerCallback(s)} onClose={closePicker} />
{/if}

<div class="page">
  <div class="page-header-bar">
    <div class="page-title-group">
      <h2 class="page-title">今日總覽</h2>
      <div class="meta-row">
        {#if displayDate}
          <span class="date-pill">{displayDate}</span>
        {/if}
        {#if clockStr}
          <span class="clock-pill">
            <Clock size={13} />
            {clockStr}
          </span>
        {/if}
      </div>
    </div>

    <div class="header-actions">
      {#if dutyModified || lunchModified}
        <button class="btn-outline btn-sm" on:click={resetAll}>
          <RotateCcw size={14} />
          還原預設排程
        </button>
      {/if}
      <button class="btn-secondary btn-sm" on:click={onOpenDisplay}>
        <Monitor size={14} />
        開啟展示模式
      </button>
    </div>
  </div>

  {#if loading}
    <div class="card loading-card">
      <div class="spinner"></div>
      <p>正在載入今日排程…</p>
    </div>
  {:else if !isWorkday}
    <div class="rest-layout">
      <div class="card rest-card">
        <div class="rest-emblem">
          <PartyPopper size={36} />
        </div>
        <h3>今天是休息日</h3>
        <p>週末或國定假日期間無需安排值日生與抬餐，好好休息吧！</p>
      </div>

      {#if missingHomework.length > 0}
        <div class="card section-card">
          <div class="section-header">
            <span class="icon-badge rose"><FileText size={16} /></span>
            <div class="section-heading">
              <h3 class="section-title">待追蹤作業未交</h3>
              <span class="section-meta">{missingHomework.length} 項紀錄</span>
            </div>
          </div>
          <div class="homework-list">
            {#each missingHomework as hw}
              <div class="homework-item">
                <div class="hw-head">
                  <span class="hw-subject">{hw.subject}</span>
                  {#if hw.note}<span class="hw-note">{hw.note}</span>{/if}
                </div>
                <div class="hw-chips">
                  {#each hw.students as seat}
                    <span class="hw-chip">{seat}號 {allStudents.find(s => s.seat_number === seat)?.name || ''}</span>
                  {/each}
                </div>
              </div>
            {/each}
          </div>
        </div>
      {/if}
    </div>
  {:else}
    <div class="home-grid">
      <!-- Left: Timetable -->
      <section class="card section-card timetable-section">
        <div class="section-header">
          <span class="icon-badge emerald"><BookOpen size={16} /></span>
          <div class="section-heading">
            <h3 class="section-title">今日課表</h3>
            <span class="section-meta">{todayClasses.length > 0 ? `共 ${todayClasses.length} 節` : '尚未排課'}</span>
          </div>
        </div>

        {#if todayClasses.length > 0}
          <div class="class-list">
            {#each todayClasses as cls}
              <div
                class="class-row"
                class:active={cls.idx === currentPeriod}
                class:lunch-break={cls.idx === 4}
              >
                <span class="period-badge">{cls.shortLabel}</span>
                <div class="class-main">
                  <span class="subject">{cls.subject}</span>
                  {#if cls.time}
                    <span class="period-time">{cls.time}</span>
                  {/if}
                </div>
                {#if cls.idx === currentPeriod}
                  <span class="now-pill">
                    <span class="pulse-dot"></span>
                    進行中
                  </span>
                {/if}
              </div>
            {/each}
          </div>
        {:else}
          <div class="empty-inline">今日無課程安排，可至「課表設定」編輯。</div>
        {/if}
      </section>

      <!-- Right: Duty + Lunch + Homework -->
      <div class="right-panel">
        <section class="card section-card">
          <div class="section-header">
            <span class="icon-badge teal"><Brush size={16} /></span>
            <div class="section-heading">
              <h3 class="section-title">今日值日生</h3>
              <span class="section-meta">點擊學生可臨時替換</span>
            </div>
            {#if dutyModified}
              <span class="badge badge-accent">已調整</span>
            {/if}
          </div>

          {#if dutyStudents && dutyStudents.length > 0}
            <div class="chip-grid">
              {#each dutyStudents as student, i}
                <button class="student-tile" title="點擊臨時替換" on:click={() => replaceDuty(i)}>
                  <span class="seat-pill">{student.seat_number}</span>
                  <span class="student-tile-name">{student.name}</span>
                  <span class="swap-icon"><ArrowLeftRight size={13} /></span>
                </button>
              {/each}
            </div>
          {:else}
            <div class="empty-inline">今日無值日生</div>
          {/if}
        </section>

        <section class="card section-card">
          <div class="section-header">
            <span class="icon-badge amber"><UtensilsCrossed size={16} /></span>
            <div class="section-heading">
              <h3 class="section-title">抬餐分配</h3>
              <span class="section-meta">點擊項目可臨時替換</span>
            </div>
            {#if lunchModified}
              <span class="badge badge-warning">已調整</span>
            {/if}
          </div>

          {#if lunchAssignments && lunchAssignments.length > 0}
            <div class="lunch-list">
              {#each lunchAssignments as a, i}
                <button class="lunch-row" title="點擊臨時替換" on:click={() => replaceLunch(i)}>
                  <div class="lunch-student">
                    <span class="lunch-seat">{a.student.seat_number}號</span>
                    <span class="lunch-name">{a.student.name}</span>
                  </div>
                  <div class="lunch-right">
                    <span class="bucket-tag">{a.bucket}</span>
                    <span class="swap-icon"><ArrowLeftRight size={13} /></span>
                  </div>
                </button>
              {/each}
            </div>
          {:else}
            <div class="empty-inline">今日無抬餐人員</div>
          {/if}
        </section>

        {#if missingHomework.length > 0}
          <section class="card section-card">
            <div class="section-header">
              <span class="icon-badge rose"><FileText size={16} /></span>
              <div class="section-heading">
                <h3 class="section-title">作業未交</h3>
                <span class="section-meta">{missingHomework.length} 項提醒</span>
              </div>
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
                      <span class="hw-chip">{seat}號 {allStudents.find(s => s.seat_number === seat)?.name || ''}</span>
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
  .meta-row {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-top: 4px;
  }

  .date-pill {
    font-size: 13px;
    color: var(--text-secondary);
    font-weight: 500;
  }

  .clock-pill {
    display: inline-flex;
    align-items: center;
    gap: 4px;
    font-size: 12px;
    font-weight: 600;
    font-variant-numeric: tabular-nums;
    color: var(--accent);
    background: var(--accent-soft);
    padding: 2px 9px;
    border-radius: 999px;
  }

  .header-actions {
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .loading-card {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 12px;
    padding: 64px 20px;
    color: var(--text-secondary);
  }

  .spinner {
    width: 24px;
    height: 24px;
    border: 2.5px solid var(--border);
    border-top-color: var(--accent);
    border-radius: 50%;
    animation: spin 0.75s linear infinite;
  }

  @keyframes spin {
    to { transform: rotate(360deg); }
  }

  /* Rest day */
  .rest-layout {
    display: flex;
    flex-direction: column;
    gap: 18px;
    max-width: 680px;
  }

  .rest-card {
    text-align: center;
    padding: 52px 32px;
    background: linear-gradient(180deg, #ffffff 0%, #faf9f5 100%);
  }

  .rest-emblem {
    width: 72px;
    height: 72px;
    border-radius: 20px;
    background: var(--warning-soft);
    border: 1px solid var(--warning-border);
    color: var(--warning);
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 0 auto 18px;
  }

  .rest-card h3 {
    font-size: 20px;
    font-weight: 700;
    margin-bottom: 6px;
    color: var(--text-primary);
  }

  .rest-card p {
    color: var(--text-secondary);
    font-size: 14px;
  }

  /* Main Dashboard Grid */
  .home-grid {
    display: grid;
    grid-template-columns: minmax(0, 1.25fr) minmax(320px, 1fr);
    gap: 20px;
    align-items: start;
  }

  .section-card {
    padding: 20px;
  }

  .section-header {
    display: flex;
    align-items: center;
    gap: 11px;
    margin-bottom: 16px;
  }

  .section-heading {
    display: flex;
    flex-direction: column;
    flex: 1;
    min-width: 0;
  }

  .section-title {
    font-size: 15px;
    font-weight: 700;
    color: var(--text-primary);
    line-height: 1.25;
  }

  .section-meta {
    font-size: 11.5px;
    color: var(--text-tertiary);
  }

  .icon-badge {
    width: 34px;
    height: 34px;
    border-radius: 10px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }

  .icon-badge.emerald { background: #ecfdf5; color: #059669; }
  .icon-badge.teal { background: #e6f4f1; color: #0f766e; }
  .icon-badge.amber { background: #fffbeb; color: #d97706; }
  .icon-badge.rose { background: #fff1f2; color: #e11d48; }

  /* Timetable List */
  .class-list {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  .class-row {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 10px 14px;
    border-radius: 11px;
    background: var(--bg-subtle);
    border: 1px solid transparent;
    transition: background 0.15s, border-color 0.15s;
  }

  .class-row.lunch-break {
    background: #fdfaf3;
  }

  .class-row.active {
    background: #ecfdf5;
    border-color: #a7f3d0;
  }

  .period-badge {
    width: 30px;
    height: 30px;
    border-radius: 9px;
    background: var(--bg-secondary);
    border: 1px solid var(--border);
    color: var(--text-secondary);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 13px;
    font-weight: 700;
    font-variant-numeric: tabular-nums;
    flex-shrink: 0;
  }

  .class-row.lunch-break .period-badge {
    background: var(--warning-soft);
    border-color: var(--warning-border);
    color: #b45309;
  }

  .class-row.active .period-badge {
    background: #059669;
    border-color: #059669;
    color: #ffffff;
  }

  .class-main {
    display: flex;
    align-items: baseline;
    gap: 10px;
    flex: 1;
    min-width: 0;
  }

  .subject {
    font-size: 15px;
    font-weight: 600;
    color: var(--text-primary);
  }

  .period-time {
    font-size: 12px;
    color: var(--text-tertiary);
    font-variant-numeric: tabular-nums;
  }

  .now-pill {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    font-size: 11px;
    font-weight: 700;
    background: #059669;
    color: #ffffff;
    padding: 3px 10px;
    border-radius: 999px;
  }

  .pulse-dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: #a7f3d0;
    animation: pulse 1.6s ease-in-out infinite;
  }

  @keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.45; transform: scale(0.8); }
  }

  /* Right Panel */
  .right-panel {
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  /* Duty Tiles */
  .chip-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(128px, 1fr));
    gap: 8px;
  }

  .student-tile {
    display: flex;
    align-items: center;
    justify-content: flex-start;
    gap: 8px;
    background: #f3faf8;
    border: 1px solid #d1ece6;
    border-radius: 10px;
    padding: 10px 12px;
    width: 100%;
  }

  .student-tile:hover {
    background: #e2f4ef;
    border-color: #99d6c9;
  }

  .seat-pill {
    min-width: 24px;
    height: 24px;
    padding: 0 6px;
    border-radius: 7px;
    background: #0f766e;
    color: #ffffff;
    font-size: 11.5px;
    font-weight: 700;
    font-variant-numeric: tabular-nums;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }

  .student-tile-name {
    font-size: 14px;
    font-weight: 700;
    color: var(--text-primary);
    flex: 1;
    text-align: left;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .swap-icon {
    color: var(--text-tertiary);
    opacity: 0;
    display: inline-flex;
    transition: opacity 0.15s;
  }

  .student-tile:hover .swap-icon,
  .lunch-row:hover .swap-icon {
    opacity: 1;
  }

  /* Lunch List */
  .lunch-list {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  .lunch-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 9px 12px;
    background: #fffcf2;
    border: 1px solid #f7e6b7;
    border-radius: 10px;
    width: 100%;
  }

  .lunch-row:hover {
    background: #fef6d8;
    border-color: #f2d282;
  }

  .lunch-student {
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .lunch-seat {
    font-size: 12px;
    font-weight: 700;
    color: #b45309;
    font-variant-numeric: tabular-nums;
  }

  .lunch-name {
    font-size: 13.5px;
    font-weight: 600;
    color: var(--text-primary);
  }

  .lunch-right {
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .bucket-tag {
    background: #fef3c7;
    color: #92400e;
    padding: 2px 10px;
    border-radius: 999px;
    font-size: 11.5px;
    font-weight: 700;
  }

  /* Homework */
  .homework-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .homework-item {
    display: flex;
    flex-direction: column;
    gap: 6px;
    padding: 10px 12px;
    background: #fff8f8;
    border: 1px solid #fde2e4;
    border-radius: 10px;
  }

  .hw-head {
    display: flex;
    align-items: baseline;
    gap: 8px;
    flex-wrap: wrap;
  }

  .hw-subject {
    font-size: 13.5px;
    font-weight: 700;
    color: #9f1239;
  }

  .hw-note {
    font-size: 12px;
    color: var(--text-secondary);
  }

  .hw-chips {
    display: flex;
    flex-wrap: wrap;
    gap: 5px;
  }

  .hw-chip {
    background: #ffe4e6;
    color: #9f1239;
    padding: 2px 9px;
    border-radius: 6px;
    font-size: 12px;
    font-weight: 600;
  }

  .empty-inline {
    color: var(--text-tertiary);
    font-size: 13px;
    padding: 12px 0 4px;
  }

  @media (max-width: 860px) {
    .home-grid {
      grid-template-columns: 1fr;
    }
  }
</style>
