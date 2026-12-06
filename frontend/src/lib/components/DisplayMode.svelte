<script lang="ts">
  import { onMount, onDestroy } from 'svelte';
  import { GetTodayDuty, GetTimetable, GetSettings, GetMissingHomework, GetStudents } from '../../../wailsjs/go/main/App';
  import { BookOpen, Brush, UtensilsCrossed, FileText, Minimize2 } from 'lucide-svelte';

  export let onExit: () => void = () => {};

  const dayLabels = ['日', '一', '二', '三', '四', '五', '六'];
  const periodLabels = ['1', '2', '3', '4', '午休', '5', '6', '7'];

  let now = new Date();
  let clockStr = '';
  let dateStr = '';
  let dutyStudents: any[] = [];
  let lunchAssignments: any[] = [];
  let todayClasses: { period: string; subject: string; idx: number; time: string }[] = [];
  let currentPeriod = -1;
  let periodTimes: string[] = [];
  let clockInterval: ReturnType<typeof setInterval>;
  let missingHomework: { subject: string; students: number[]; note: string }[] = [];
  let allStudents: { seat_number: number; name: string }[] = [];

  function updateClock() {
    now = new Date();
    const hh = String(now.getHours()).padStart(2, '0');
    const mm = String(now.getMinutes()).padStart(2, '0');
    const ss = String(now.getSeconds()).padStart(2, '0');
    clockStr = `${hh}:${mm}:${ss}`;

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

  async function load() {
    const [result, settings, tt, hwData, studentsData] = await Promise.all([
      GetTodayDuty(),
      GetSettings(),
      GetTimetable(),
      GetMissingHomework(),
      GetStudents()
    ]);
    const d = new Date();
    const mm = String(d.getMonth() + 1).padStart(2, '0');
    const dd = String(d.getDate()).padStart(2, '0');
    dateStr = `${d.getFullYear()} 年 ${mm} 月 ${dd} 日 星期${dayLabels[d.getDay()]}`;
    dutyStudents = result.dutyStudents || [];
    lunchAssignments = result.lunchAssignments || [];
    periodTimes = settings.period_times || [];

    const dow = d.getDay();
    if (dow >= 1 && dow <= 5 && tt) {
      const dayClasses = tt[dow - 1] || [];
      const classes: typeof todayClasses = [];
      for (let i = 0; i < dayClasses.length; i++) {
        if (i === 4) {
          classes.push({ period: periodLabels[i], subject: dayClasses[i] || '午休', idx: i, time: periodTimes[i] || '' });
        } else if (dayClasses[i]) {
          classes.push({ period: periodLabels[i], subject: dayClasses[i], idx: i, time: periodTimes[i] || '' });
        }
      }
      todayClasses = classes;
    }

    missingHomework = hwData || [];
    allStudents = studentsData || [];

    updateClock();
  }

  onMount(() => {
    updateClock();
    load();
    clockInterval = setInterval(updateClock, 1000);
  });

  onDestroy(() => clearInterval(clockInterval));
</script>

<div class="display">
  <header class="display-header">
    <div class="header-left">
      <span class="date">{dateStr}</span>
    </div>
    <div class="header-right">
      <span class="clock">{clockStr}</span>
      <button class="exit-btn" on:click={onExit} title="按 ESC 退出展示模式">
        <Minimize2 size={16} />
        <span>ESC 退出</span>
      </button>
    </div>
  </header>

  <div class="display-body">
    <!-- Left: Timetable -->
    <div class="panel-left">
      <div class="section-card timetable-card">
        <div class="card-head">
          <span class="head-icon emerald"><BookOpen size={20} /></span>
          <h2>今日課表</h2>
        </div>
        {#if todayClasses.length > 0}
          <!-- svelte-ignore a11y-no-noninteractive-tabindex -->
          <div class="class-list" tabindex="0" role="region" aria-label="今日課表">
            {#each todayClasses as cls}
              <div class="class-row" class:active={cls.idx === currentPeriod} class:lunch-break={cls.idx === 4}>
                <span class="period-num">{cls.period}</span>
                <span class="subject">{cls.subject}</span>
                {#if cls.time}
                  <span class="period-time">{cls.time}</span>
                {/if}
                {#if cls.idx === currentPeriod}
                  <span class="now-tag">進行中</span>
                {/if}
              </div>
            {/each}
          </div>
        {:else}
          <p class="no-data">今日無課程</p>
        {/if}
      </div>
    </div>

    <!-- Right: Duty + Lunch + Homework -->
    <div class="panel-right" class:has-homework={missingHomework.length > 0}>
      <div class="section-card duty-card">
        <div class="card-head">
          <span class="head-icon teal"><Brush size={20} /></span>
          <h2>今日值日生</h2>
        </div>
        <!-- svelte-ignore a11y-no-noninteractive-tabindex -->
        <div class="duty-list" tabindex="0" role="region" aria-label="今日值日生">
          {#if dutyStudents.length > 0}
            {#each dutyStudents as s}
              <div class="duty-chip">
                <span class="seat">{s.seat_number}</span>
                <span class="name">{s.name}</span>
              </div>
            {/each}
          {:else}
            <p class="no-data">今日無值日</p>
          {/if}
        </div>
      </div>

      <div class="section-card lunch-card">
        <div class="card-head">
          <span class="head-icon amber"><UtensilsCrossed size={20} /></span>
          <h2>抬餐同學</h2>
        </div>
        <!-- svelte-ignore a11y-no-noninteractive-tabindex -->
        <div class="lunch-list" tabindex="0" role="region" aria-label="抬餐同學">
          {#if lunchAssignments.length > 0}
            {#each lunchAssignments as a}
              <div class="lunch-row">
                <span class="student">
                  <span class="lunch-seat">{a.student.seat_number}號</span>
                  {a.student.name}
                </span>
                <span class="bucket">{a.bucket}</span>
              </div>
            {/each}
          {:else}
            <p class="no-data">今日無抬餐</p>
          {/if}
        </div>
      </div>

      {#if missingHomework.length > 0}
        <div class="section-card homework-card">
          <div class="card-head">
            <span class="head-icon rose"><FileText size={20} /></span>
            <h2>作業未交</h2>
          </div>
          <!-- svelte-ignore a11y-no-noninteractive-tabindex -->
          <div class="homework-list" tabindex="0" role="region" aria-label="作業未交">
            {#each missingHomework as hw}
              <div class="homework-item">
                <span class="hw-subject">{hw.subject}</span>
                <div class="hw-students">
                  {#each hw.students as seat}
                    <span class="hw-name">{seat}號 {allStudents.find(s => s.seat_number === seat)?.name || ''}</span>
                  {/each}
                </div>
                {#if hw.note}
                  <span class="hw-note">{hw.note}</span>
                {/if}
              </div>
            {/each}
          </div>
        </div>
      {/if}
    </div>
  </div>
</div>

<style>
  .display {
    position: fixed;
    inset: 0;
    z-index: 9000;
    background: #f4f2ec;
    color: #1c1917;
    display: flex;
    flex-direction: column;
    padding: 28px 36px;
    box-sizing: border-box;
    overflow: hidden;
    font-family: var(--font-family);
    user-select: none;
  }

  .display-header {
    flex-shrink: 0;
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 24px;
    padding-bottom: 18px;
    border-bottom: 1px solid #e3dfd4;
  }

  .date {
    font-size: 32px;
    font-weight: 700;
    letter-spacing: -0.02em;
    color: #1c1917;
  }

  .header-right {
    display: flex;
    align-items: center;
    gap: 20px;
  }

  .clock {
    font-size: 46px;
    font-weight: 800;
    font-variant-numeric: tabular-nums;
    color: #0f766e;
    letter-spacing: -0.02em;
    line-height: 1;
  }

  .exit-btn {
    background: rgba(255, 255, 255, 0.8);
    border: 1px solid #ddd8cc;
    color: #57534e;
    padding: 8px 14px;
    border-radius: 10px;
    font-size: 13px;
    font-weight: 600;
    opacity: 0.6;
    transition: opacity 0.2s, background 0.15s;
  }

  .exit-btn:hover {
    opacity: 1;
    background: #ffffff;
    color: #1c1917;
  }

  .display-body {
    flex: 1;
    display: grid;
    grid-template-columns: minmax(0, 1.15fr) minmax(0, 400px);
    gap: 22px;
    min-height: 0;
  }

  .panel-left {
    display: flex;
    flex-direction: column;
    min-height: 0;
    min-width: 0;
  }

  .panel-right {
    display: grid;
    grid-template-rows: minmax(0, 1fr) minmax(0, 1.8fr);
    gap: 18px;
    min-height: 0;
    min-width: 0;
  }

  .panel-right.has-homework {
    grid-template-rows: minmax(0, 0.9fr) minmax(0, 1.6fr) minmax(0, 1.5fr);
  }

  .section-card {
    display: flex;
    flex-direction: column;
    min-height: 0;
    min-width: 0;
    overflow: hidden;
    overflow-wrap: anywhere;
    background: #ffffff;
    border: 1px solid #e6e2d8;
    border-radius: 18px;
    padding: 22px 24px;
    box-shadow: 0 2px 8px rgba(28, 25, 23, 0.04);
  }

  .card-head {
    flex-shrink: 0;
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 16px;
  }

  .head-icon {
    width: 36px;
    height: 36px;
    border-radius: 10px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
  }

  .head-icon.emerald { background: #ecfdf5; color: #059669; }
  .head-icon.teal { background: #e6f4f1; color: #0f766e; }
  .head-icon.amber { background: #fffbeb; color: #d97706; }
  .head-icon.rose { background: #fff1f2; color: #e11d48; }

  .card-head h2 {
    margin: 0;
    font-size: 19px;
    font-weight: 700;
    color: #1c1917;
  }

  .timetable-card {
    flex: 1;
  }

  .class-list,
  .duty-list,
  .lunch-list,
  .homework-list {
    min-height: 0;
    overflow-y: auto;
    overscroll-behavior: contain;
    scrollbar-gutter: stable;
  }

  /* Timetable */
  .class-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  .class-row {
    display: flex;
    align-items: center;
    gap: 16px;
    padding: 13px 18px;
    border-radius: 12px;
    background: #faf9f6;
    border: 1.5px solid transparent;
    transition: background 0.2s, border-color 0.2s;
  }

  .class-row.lunch-break {
    background: #fdfaf2;
  }

  .class-row.active {
    background: #ecfdf5;
    border-color: #6ee7b7;
  }

  .period-num {
    min-width: 44px;
    height: 40px;
    padding: 0 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 10px;
    background: #ffffff;
    border: 1px solid #e6e2d8;
    font-size: 16px;
    font-weight: 700;
    color: #57534e;
    flex-shrink: 0;
  }

  .class-row.active .period-num {
    background: #059669;
    border-color: #059669;
    color: #ffffff;
  }

  .subject {
    font-size: 24px;
    font-weight: 700;
    flex: 1;
    color: #1c1917;
  }

  .period-time {
    font-size: 15px;
    font-weight: 600;
    color: #9c968d;
    font-variant-numeric: tabular-nums;
  }

  .now-tag {
    font-size: 13px;
    font-weight: 700;
    background: #059669;
    color: #ffffff;
    padding: 4px 12px;
    border-radius: 999px;
  }

  /* Duty */
  .duty-list {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    align-content: flex-start;
  }

  .duty-chip {
    display: flex;
    align-items: center;
    gap: 10px;
    background: #f0fdfa;
    border: 1px solid #ccebe4;
    padding: 10px 16px;
    border-radius: 12px;
  }

  .duty-chip .seat {
    min-width: 28px;
    height: 28px;
    padding: 0 6px;
    border-radius: 8px;
    background: #0f766e;
    color: #ffffff;
    font-size: 14px;
    font-weight: 700;
    display: inline-flex;
    align-items: center;
    justify-content: center;
  }

  .duty-chip .name {
    font-size: 21px;
    font-weight: 700;
    color: #1c1917;
  }

  /* Lunch */
  .lunch-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  .lunch-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 14px;
    background: #fffcf2;
    border: 1px solid #f7e6b7;
    border-radius: 10px;
  }

  .student {
    font-size: 17px;
    font-weight: 700;
    color: #1c1917;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .lunch-seat {
    font-size: 14px;
    color: #b45309;
    font-variant-numeric: tabular-nums;
  }

  .bucket {
    background: #fef3c7;
    color: #92400e;
    padding: 4px 12px;
    border-radius: 999px;
    font-size: 13px;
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
    background: #fff8f8;
    border: 1px solid #fde2e4;
    padding: 10px 14px;
    border-radius: 10px;
  }

  .hw-subject {
    font-size: 17px;
    font-weight: 700;
    color: #9f1239;
  }

  .hw-students {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
  }

  .hw-name {
    max-width: 100%;
    box-sizing: border-box;
    background: #ffe4e6;
    color: #9f1239;
    padding: 5px 11px;
    border-radius: 8px;
    font-size: 15px;
    font-weight: 700;
  }

  .hw-note {
    font-size: 13px;
    color: #68635c;
  }

  .no-data {
    color: #9c968d;
    font-size: 16px;
  }

  @media (max-height: 800px), (max-width: 900px) {
    .display { padding: 16px 22px; }
    .display-header { margin-bottom: 14px; padding-bottom: 12px; }
    .date { font-size: 24px; }
    .clock { font-size: 34px; }
    .display-body { gap: 14px; grid-template-columns: minmax(0, 1.1fr) minmax(0, 340px); }
    .panel-right { gap: 12px; }
    .section-card { padding: 14px 16px; }
    .card-head { margin-bottom: 10px; }
    .card-head h2 { font-size: 16px; }
    .class-row { padding: 8px 12px; }
    .subject { font-size: 19px; }
    .duty-chip { padding: 8px 12px; }
    .duty-chip .name { font-size: 18px; }
    .lunch-row { padding: 8px 12px; }
    .student { font-size: 15px; }
  }
</style>
