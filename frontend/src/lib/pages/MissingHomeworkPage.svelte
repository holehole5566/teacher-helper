<script lang="ts">
  import { draftGuard, markDraftSaved } from '../stores/draft';
  import { onMount } from 'svelte';
  import { GetMissingHomework, SaveMissingHomework, GetTimetable, GetStudents } from '../../../wailsjs/go/main/App';
  import { verifyAndRun } from '../stores/auth';
  import { Save, CircleCheck, Trash2, Plus, ChevronDown, ChevronUp, X, Users } from 'lucide-svelte';

  let ready = false;

  interface HomeworkRecord {
    subject: string;
    students: number[];
    note: string;
  }

  let records: HomeworkRecord[] = [];
  let allStudents: { seat_number: number; name: string }[] = [];
  let subjects: string[] = [];
  let showAddDropdown = false;
  let expandedPicker: number | null = null;

  let originalRecords = '';
  let hasChanges = false;

  async function load() {
    const [studentsData, tt, hwData] = await Promise.all([
      GetStudents(),
      GetTimetable(),
      GetMissingHomework()
    ]);
    allStudents = studentsData || [];
    records = hwData || [];
    originalRecords = JSON.stringify(records);
    hasChanges = false;
    const subjectSet = new Set<string>();
    for (const day of (tt || [])) {
      for (const s of day) {
        if (s && s.trim()) subjectSet.add(s.trim());
      }
    }
    subjects = [...subjectSet].sort();
  }

  function markChanged() {
    hasChanges = JSON.stringify(records) !== originalRecords;
  }

  async function handleSave() {
    try {
      await verifyAndRun(async () => {
        await SaveMissingHomework(records);
      }, '儲存作業紀錄');
      originalRecords = JSON.stringify(records);
      hasChanges = false;
      markDraftSaved();
    } catch (e: any) {
      if (e.message !== '驗證失敗或已取消') {
        alert('儲存失敗: ' + e.message);
      }
    }
  }

  function addRecord(subject: string) {
    records = [...records, { subject, students: [], note: '' }];
    expandedPicker = records.length - 1;
    showAddDropdown = false;
    markChanged();
  }

  function deleteRecord(index: number) {
    const record = records[index];
    if (!confirm(`確定刪除「${record.subject}」作業紀錄（${record.students.length} 位未交）？\n儲存後將無法復原。`)) return;
    expandedPicker = null;
    records = records.filter((_, i) => i !== index);
    markChanged();
  }

  function toggleStudent(recordIndex: number, seatNumber: number) {
    const rec = records[recordIndex];
    if (rec.students.includes(seatNumber)) {
      rec.students = rec.students.filter(s => s !== seatNumber);
    } else {
      rec.students = [...rec.students, seatNumber].sort((a, b) => a - b);
    }
    records = records;
    markChanged();
  }

  function removeStudent(recordIndex: number, seatNumber: number) {
    records[recordIndex].students = records[recordIndex].students.filter(s => s !== seatNumber);
    records = records;
    markChanged();
  }

  function updateNote(recordIndex: number, value: string) {
    records[recordIndex].note = value;
    records = records;
    markChanged();
  }

  function getStudentName(seatNumber: number): string {
    const s = allStudents.find(st => st.seat_number === seatNumber);
    return s ? s.name : `${seatNumber}號`;
  }

  function togglePicker(index: number) {
    expandedPicker = expandedPicker === index ? null : index;
  }

  onMount(() => {
    load()
      .then(() => { ready = true; })
      .catch((e) => alert('載入失敗，請重新開啟此頁：' + e));
  });
</script>

<!-- svelte-ignore a11y-click-events-have-key-events -->
<!-- svelte-ignore a11y-no-static-element-interactions -->
{#if showAddDropdown}
  <div class="dropdown-backdrop" on:click={() => (showAddDropdown = false)}></div>
{/if}

<div class="page" use:draftGuard={{ value: JSON.stringify(records), ready, save: handleSave }}>
  <div class="page-header-bar sticky-header">
    <div class="page-title-group">
      <h2 class="page-title">作業未交管理</h2>
      <p class="page-subtitle">登記各科缺交作業同學，將同步顯示於今日總覽與展示模式</p>
    </div>

    <div class="header-actions">
      {#if hasChanges}
        <button class="btn-success animate-fade" on:click={handleSave}>
          <Save size={15} />
          儲存變更
        </button>
      {/if}
      <div class="add-wrapper">
        <button class="btn-primary" on:click={() => (showAddDropdown = !showAddDropdown)}>
          <Plus size={15} />
          新增作業紀錄
        </button>
        {#if showAddDropdown}
          <div class="dropdown">
            <div class="dropdown-header">選擇科目</div>
            {#each subjects as subj}
              <button class="dropdown-item" on:click={() => addRecord(subj)}>{subj}</button>
            {/each}
            {#if subjects.length === 0}
              <div class="dropdown-empty">請先至「課表設定」新增科目</div>
            {/if}
          </div>
        {/if}
      </div>
    </div>
  </div>

  {#if records.length === 0}
    <div class="card empty-card">
      <div class="empty-emblem">
        <CircleCheck size={34} />
      </div>
      <h3>全班作業皆已繳交！</h3>
      <p>目前沒有未交作業紀錄，點擊右上角「新增作業紀錄」即可登記。</p>
    </div>
  {:else}
    <div class="records-list">
      {#each records as record, i}
        <div class="card record-card">
          <div class="record-header">
            <div class="record-title-group">
              <span class="subject-pill">{record.subject}</span>
              <span class="count-label">{record.students.length} 位未交</span>
            </div>
            <button class="btn-icon delete-btn" on:click={() => deleteRecord(i)} title="刪除此紀錄">
              <Trash2 size={16} />
            </button>
          </div>

          <div class="note-row">
            <input
              type="text"
              class="note-input"
              placeholder="新增備註，例如：習作第 12 頁、訂正考卷（選填）"
              value={record.note}
              on:input={(e) => updateNote(i, e.currentTarget.value)}
            />
          </div>

          <div class="selected-students">
            {#if record.students.length > 0}
              {#each record.students as seat}
                <span class="student-chip">
                  <span class="chip-seat">{seat}號</span>
                  {getStudentName(seat)}
                  <button class="chip-remove" on:click={() => removeStudent(i, seat)} title="移除">
                    <X size={12} />
                  </button>
                </span>
              {/each}
            {:else}
              <span class="no-students">尚未選擇未交學生</span>
            {/if}
          </div>

          <button class="btn-outline btn-sm picker-toggle" on:click={() => togglePicker(i)}>
            <Users size={14} />
            {expandedPicker === i ? '收起學生名單' : '點選未交學生'}
            {#if expandedPicker === i}
              <ChevronUp size={14} />
            {:else}
              <ChevronDown size={14} />
            {/if}
          </button>

          {#if expandedPicker === i}
            <div class="student-grid">
              {#each allStudents as student}
                {@const checked = record.students.includes(student.seat_number)}
                <button
                  type="button"
                  class="student-toggle"
                  class:selected={checked}
                  on:click={() => toggleStudent(i, student.seat_number)}
                >
                  <span class="toggle-seat">{student.seat_number}</span>
                  <span class="toggle-name">{student.name}</span>
                </button>
              {/each}
            </div>
          {/if}
        </div>
      {/each}
    </div>
  {/if}
</div>

<style>
  .dropdown-backdrop {
    position: fixed;
    inset: 0;
    z-index: 90;
  }

  .sticky-header {
    position: sticky;
    top: -26px;
    z-index: 95;
    background: var(--bg-primary);
    padding: 16px 0 14px;
    margin-top: -16px;
    margin-bottom: 18px;
  }

  .header-actions {
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .add-wrapper {
    position: relative;
  }

  .dropdown {
    position: absolute;
    top: calc(100% + 6px);
    right: 0;
    background: var(--bg-secondary);
    border: 1px solid var(--border);
    border-radius: 12px;
    box-shadow: var(--shadow-lg);
    z-index: 100;
    min-width: 170px;
    max-height: 280px;
    overflow-y: auto;
    padding: 6px;
  }

  .dropdown-header {
    font-size: 11px;
    font-weight: 600;
    color: var(--text-tertiary);
    padding: 6px 10px 4px;
  }

  .dropdown-item {
    display: flex;
    justify-content: flex-start;
    width: 100%;
    padding: 8px 10px;
    border-radius: 8px;
    background: transparent;
    color: var(--text-primary);
    font-size: 13.5px;
    font-weight: 500;
  }

  .dropdown-item:hover {
    background: var(--accent-soft);
    color: var(--accent);
  }

  .dropdown-empty {
    padding: 10px;
    color: var(--text-secondary);
    font-size: 12.5px;
  }

  .empty-card {
    text-align: center;
    padding: 56px 24px;
    max-width: 560px;
  }

  .empty-emblem {
    width: 64px;
    height: 64px;
    border-radius: 18px;
    background: var(--success-soft);
    border: 1px solid var(--success-border);
    color: var(--success-bright);
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 0 auto 16px;
  }

  .empty-card h3 {
    font-size: 18px;
    font-weight: 700;
    margin-bottom: 6px;
  }

  .empty-card p {
    color: var(--text-secondary);
    font-size: 13.5px;
  }

  .records-list {
    display: flex;
    flex-direction: column;
    gap: 14px;
  }

  .record-card {
    padding: 18px 20px;
  }

  .record-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 12px;
  }

  .record-title-group {
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .subject-pill {
    background: var(--danger-soft);
    color: #9f1239;
    border: 1px solid var(--danger-border);
    padding: 4px 12px;
    border-radius: 8px;
    font-size: 14px;
    font-weight: 700;
  }

  .count-label {
    font-size: 12.5px;
    font-weight: 600;
    color: var(--text-secondary);
  }

  .delete-btn {
    color: var(--text-tertiary);
  }

  .delete-btn:hover {
    background: var(--danger-soft);
    color: var(--danger);
  }

  .note-row {
    margin-bottom: 12px;
  }

  .note-input {
    width: 100%;
    background: var(--bg-subtle);
  }

  .note-input:focus {
    background: var(--bg-secondary);
  }

  .selected-students {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 6px;
    margin-bottom: 12px;
    min-height: 30px;
  }

  .student-chip {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    background: #fff1f2;
    border: 1px solid #fecdd3;
    color: #9f1239;
    padding: 4px 8px 4px 10px;
    border-radius: 8px;
    font-size: 13px;
    font-weight: 600;
  }

  .chip-seat {
    font-size: 11.5px;
    opacity: 0.8;
    font-variant-numeric: tabular-nums;
  }

  .chip-remove {
    background: transparent;
    color: #9f1239;
    padding: 2px;
    border-radius: 4px;
  }

  .chip-remove:hover {
    background: #fecdd3;
  }

  .no-students {
    color: var(--text-tertiary);
    font-size: 13px;
  }

  .picker-toggle {
    font-weight: 600;
  }

  .student-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(126px, 1fr));
    gap: 7px;
    margin-top: 12px;
    padding: 12px;
    background: var(--bg-subtle);
    border: 1px solid var(--border);
    border-radius: 12px;
  }

  .student-toggle {
    display: flex;
    align-items: center;
    justify-content: flex-start;
    gap: 7px;
    padding: 7px 10px;
    border-radius: 9px;
    background: var(--bg-secondary);
    border: 1px solid var(--border);
    color: var(--text-primary);
    font-size: 13px;
    font-weight: 500;
  }

  .student-toggle:hover {
    border-color: var(--border-strong);
  }

  .student-toggle.selected {
    background: #fff1f2;
    border-color: #fda4af;
    color: #9f1239;
    font-weight: 600;
  }

  .toggle-seat {
    min-width: 22px;
    height: 22px;
    padding: 0 5px;
    border-radius: 6px;
    background: var(--bg-muted);
    color: var(--text-secondary);
    font-size: 11px;
    font-weight: 700;
    font-variant-numeric: tabular-nums;
    display: inline-flex;
    align-items: center;
    justify-content: center;
  }

  .student-toggle.selected .toggle-seat {
    background: #e11d48;
    color: #ffffff;
  }

  .toggle-name {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .animate-fade {
    animation: fadeIn 0.2s var(--ease);
  }

  @keyframes fadeIn {
    from { opacity: 0; transform: scale(0.96); }
    to { opacity: 1; transform: scale(1); }
  }
</style>
