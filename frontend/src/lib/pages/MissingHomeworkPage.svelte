<script lang="ts">
  import { draftGuard, markDraftSaved } from '../stores/draft';
  import { onMount } from 'svelte';
  import { GetMissingHomework, SaveMissingHomework, GetTimetable, GetStudents } from '../../../wailsjs/go/main/App';
  import { verifyAndRun } from '../stores/auth';
  import { Save, CircleCheck, Trash2, Plus, ClipboardCheck, X } from 'lucide-svelte';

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
    allStudents = await GetStudents();
    const tt = await GetTimetable();
    records = await GetMissingHomework();
    originalRecords = JSON.stringify(records);
    hasChanges = false;
    const subjectSet = new Set<string>();
    for (const day of tt) {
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
    showAddDropdown = false;
    expandedPicker = records.length - 1;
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
      rec.students = rec.students.filter((s) => s !== seatNumber);
    } else {
      rec.students = [...rec.students, seatNumber].sort((a, b) => a - b);
    }
    records = records;
    markChanged();
  }

  function removeStudent(recordIndex: number, seatNumber: number) {
    records[recordIndex].students = records[recordIndex].students.filter((s) => s !== seatNumber);
    records = records;
    markChanged();
  }

  function updateNote(recordIndex: number, value: string) {
    records[recordIndex].note = value;
    records = records;
    markChanged();
  }

  function getStudentName(seatNumber: number): string {
    const s = allStudents.find((st) => st.seat_number === seatNumber);
    return s ? s.name : `${seatNumber}號`;
  }

  function togglePicker(index: number) {
    expandedPicker = expandedPicker === index ? null : index;
  }

  onMount(() => {
    load()
      .then(() => {
        ready = true;
      })
      .catch((e) => alert('載入失敗，請重新開啟此頁：' + e));
  });
</script>

<div class="page" use:draftGuard={{ value: JSON.stringify(records), ready, save: handleSave }}>
  <div class="page-container">
    <div class="page-header-bar sticky-bar">
      <div class="page-title-group">
        <h2 class="page-title">作業未交管理</h2>
        <p class="page-subtitle">登記各科未交作業座號，會即時同步顯示於首頁與白板總覽。</p>
      </div>
      <div class="header-actions">
        {#if hasChanges}
          <button class="btn-success" on:click={handleSave}>
            <Save size={15} /> 儲存變更
          </button>
        {/if}
        <div class="add-wrapper">
          <button class="btn-primary" on:click={() => (showAddDropdown = !showAddDropdown)}>
            <Plus size={15} /> 新增作業
          </button>
          {#if showAddDropdown}
            <div class="dropdown">
              {#each subjects as subj}
                <button class="dropdown-item" on:click={() => addRecord(subj)}>{subj}</button>
              {/each}
              {#if subjects.length === 0}
                <div class="dropdown-empty">請先設定課表</div>
              {/if}
            </div>
          {/if}
        </div>
      </div>
    </div>

    {#if records.length === 0}
      <div class="card empty-card">
        <span class="empty-icon"><CircleCheck size={48} /></span>
        <h3>全班作業都交齊了！</h3>
        <p>目前沒有未交作業紀錄，點擊右上角「新增作業」即可開始登記。</p>
      </div>
    {:else}
      <div class="records-list">
        {#each records as record, i}
          <section class="card record-card">
            <div class="record-header">
              <div class="record-title">
                <span class="icon-badge homework"><ClipboardCheck size={18} /></span>
                <h3 class="record-subject">{record.subject}</h3>
                <span class="badge badge-danger">{record.students.length} 人未交</span>
              </div>
              <button
                class="btn-icon del-btn"
                on:click={() => deleteRecord(i)}
                aria-label="刪除此紀錄"
                title="刪除此紀錄"
              >
                <Trash2 size={16} />
              </button>
            </div>

            <div class="note-row">
              <input
                type="text"
                class="note-input"
                placeholder="作業名稱或備註（選填，例：數學習作 p.24）"
                value={record.note}
                on:input={(e) => updateNote(i, e.currentTarget.value)}
              />
            </div>

            <div class="selected-students">
              {#if record.students.length > 0}
                {#each record.students as seat}
                  <span class="student-chip">
                    <span>{seat}號 {getStudentName(seat)}</span>
                    <button
                      type="button"
                      class="chip-remove"
                      aria-label={'移除 ' + seat + ' 號'}
                      on:click={() => removeStudent(i, seat)}
                    >
                      <X size={13} />
                    </button>
                  </span>
                {/each}
              {:else}
                <span class="no-students">尚未勾選未交學生</span>
              {/if}
            </div>

            <button class="btn-outline btn-sm" on:click={() => togglePicker(i)}>
              {expandedPicker === i ? '收起名單' : '勾選未交學生'}
            </button>

            {#if expandedPicker === i}
              <div class="student-grid">
                {#each allStudents as student}
                  <label
                    class="student-checkbox"
                    class:checked={record.students.includes(student.seat_number)}
                  >
                    <input
                      type="checkbox"
                      checked={record.students.includes(student.seat_number)}
                      on:change={() => toggleStudent(i, student.seat_number)}
                    />
                    <span>{student.seat_number}號 {student.name}</span>
                  </label>
                {/each}
              </div>
            {/if}
          </section>
        {/each}
      </div>
    {/if}
  </div>
</div>

<style>
  .sticky-bar {
    position: sticky;
    top: 0;
    z-index: 10;
    padding: 4px 0 12px;
    background: var(--bg-primary);
  }
  .header-actions {
    display: flex;
    align-items: center;
    gap: 10px;
    flex-wrap: wrap;
  }
  .add-wrapper {
    position: relative;
  }
  .dropdown {
    position: absolute;
    top: 100%;
    right: 0;
    margin-top: 6px;
    background: var(--bg-secondary);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    box-shadow: var(--shadow-lg);
    z-index: 100;
    min-width: 160px;
    max-height: 280px;
    overflow-y: auto;
    padding: 4px;
  }
  .dropdown-item {
    display: flex;
    justify-content: flex-start;
    width: 100%;
    min-height: 36px;
    padding: 8px 12px;
    background: transparent;
    border-radius: 7px;
    font-weight: 600;
    color: var(--text-primary);
  }
  .dropdown-item:hover {
    background: var(--accent-soft);
    color: var(--accent);
  }
  .dropdown-empty {
    padding: 12px;
    color: var(--text-secondary);
    font-size: calc(var(--ui-font, 14px) * 13 / 14);
  }

  .empty-card {
    text-align: center;
    padding: 52px 24px;
  }
  .empty-icon {
    display: inline-flex;
    color: var(--success);
    margin-bottom: 12px;
  }
  .empty-card h3 {
    font-size: calc(var(--ui-font, 14px) * 18 / 14);
    margin-bottom: 6px;
  }
  .empty-card p {
    color: var(--text-secondary);
  }

  .records-list {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 440px), 1fr));
    align-items: start;
    gap: 16px;
  }
  .record-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 12px;
  }
  .record-title {
    display: flex;
    align-items: center;
    gap: 10px;
    flex-wrap: wrap;
  }
  .record-subject {
    font-size: calc(var(--ui-font, 14px) * 16 / 14);
    font-weight: 700;
  }
  .del-btn:hover {
    background: var(--danger-bg);
    color: var(--danger);
  }

  .note-row {
    margin-bottom: 12px;
  }
  .note-input {
    width: 100%;
  }

  .selected-students {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    margin-bottom: 14px;
    min-height: 32px;
    align-items: center;
  }
  .student-chip {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    background: var(--danger-bg);
    color: #991b1b;
    border: 1px solid var(--danger-border);
    padding: 4px 6px 4px 10px;
    border-radius: 999px;
    font-size: calc(var(--ui-font, 14px) * 13 / 14);
    font-weight: 700;
    font-variant-numeric: tabular-nums;
  }
  .chip-remove {
    background: transparent;
    border: none;
    color: #991b1b;
    min-height: 22px;
    min-width: 22px;
    padding: 2px;
    border-radius: 50%;
  }
  .chip-remove:hover {
    background: #fecaca;
  }
  .no-students {
    color: var(--text-secondary);
    font-size: calc(var(--ui-font, 14px) * 13 / 14);
  }

  .student-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(min(100%, 145px), 1fr));
    gap: 8px;
    margin-top: 12px;
    padding: 12px;
    background: var(--bg-primary);
    border: 1px solid var(--border);
    border-radius: var(--radius);
  }
  .student-checkbox {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 7px 10px;
    border-radius: 8px;
    background: var(--bg-secondary);
    border: 1px solid var(--border);
    font-size: calc(var(--ui-font, 14px) * 13 / 14);
    font-weight: 600;
    cursor: pointer;
    user-select: none;
    transition: border-color 0.15s, background-color 0.15s;
  }
  .student-checkbox.checked {
    background: var(--danger-bg);
    border-color: var(--danger-border);
    color: #991b1b;
  }
  .student-checkbox input {
    cursor: pointer;
    accent-color: var(--danger);
  }
</style>
