<script lang="ts">
  import { onMount } from 'svelte';
  import { GetStudents, AddStudent, DeleteStudent, ToggleDuty, ToggleLunch, ReportError } from '../../../wailsjs/go/main/App';
  import { verifyAndRun } from '../stores/auth';
  import { UserPlus, Search, Trash2, Users } from 'lucide-svelte';

  let students: any[] = [];
  let newSeat = '';
  let newName = '';
  let searchQuery = '';
  let errorMsg = '';

  $: dutyCount = students.filter(s => s.duty_enabled).length;
  $: lunchCount = students.filter(s => s.lunch_enabled).length;
  $: filteredStudents = searchQuery.trim()
    ? students.filter(s => {
        const q = searchQuery.trim().toLowerCase();
        return String(s.seat_number).includes(q) || s.name.toLowerCase().includes(q);
      })
    : students;

  async function loadStudents() {
    students = await GetStudents();
  }

  async function handleAdd() {
    errorMsg = '';
    const seat = parseInt(newSeat);
    const name = newName.trim();
    if (!seat || !name) {
      errorMsg = '請輸入有效的座號和姓名';
      return;
    }
    try {
      await verifyAndRun(async () => {
        await AddStudent(seat, name);
      }, '新增學生');
      newSeat = '';
      newName = '';
      await loadStudents();
    } catch (e: any) {
      if (e.message !== '驗證失敗或已取消') {
        errorMsg = e?.message || String(e);
        ReportError(`新增學生失敗：${e?.message || e}`);
      }
    }
  }

  async function handleDelete(seatNumber: number) {
    const student = students.find(s => s.seat_number === seatNumber);
    if (!confirm(`確定刪除 ${seatNumber} 號 ${student?.name || ''}？\n刪除後將不再參與值日與抬餐排程，此操作無法復原。`)) return;
    try {
      await verifyAndRun(async () => {
        await DeleteStudent(seatNumber);
      }, '刪除學生');
      await loadStudents();
    } catch (e: any) {
      if (e.message !== '驗證失敗或已取消') {
        alert('刪除學生失敗: ' + e.message);
      }
    }
  }

  async function handleToggleDuty(seatNumber: number) {
    try {
      await verifyAndRun(async () => {
        await ToggleDuty(seatNumber);
      }, '修改值日狀態');
      await loadStudents();
    } catch (e: any) {
      if (e.message !== '驗證失敗或已取消') {
        alert('修改值日狀態失敗: ' + e.message);
      }
    }
  }

  async function handleToggleLunch(seatNumber: number) {
    try {
      await verifyAndRun(async () => {
        await ToggleLunch(seatNumber);
      }, '修改抬餐狀態');
      await loadStudents();
    } catch (e: any) {
      if (e.message !== '驗證失敗或已取消') {
        alert('修改抬餐狀態失敗: ' + e.message);
      }
    }
  }

  onMount(loadStudents);
</script>

<div class="page">
  <div class="page-header-bar">
    <div class="page-title-group">
      <h2 class="page-title">學生名單</h2>
      <p class="page-subtitle">管理班級座號，並設定每位同學是否參與值日與抬餐輪替</p>
    </div>
    <div class="stats-row">
      <span class="stat-pill">共 <strong>{students.length}</strong> 人</span>
      <span class="stat-pill accent">值日 <strong>{dutyCount}</strong> 人</span>
      <span class="stat-pill amber">抬餐 <strong>{lunchCount}</strong> 人</span>
    </div>
  </div>

  <div class="card toolbar-card">
    <form class="add-form" on:submit|preventDefault={handleAdd}>
      <input
        type="number"
        placeholder="座號"
        bind:value={newSeat}
        min="1"
        class="seat-input"
      />
      <input
        type="text"
        placeholder="輸入學生姓名…"
        bind:value={newName}
        class="name-input"
      />
      <button type="submit" class="btn-primary">
        <UserPlus size={15} />
        新增學生
      </button>
    </form>

    <div class="search-box">
      <Search size={15} class="search-icon" />
      <input
        type="text"
        placeholder="搜尋座號或姓名"
        bind:value={searchQuery}
        class="search-input"
      />
    </div>
  </div>

  {#if errorMsg}
    <p class="error-msg">{errorMsg}</p>
  {/if}

  <div class="card list-card">
    {#if students.length === 0}
      <div class="empty-state">
        <Users size={40} strokeWidth={1.5} />
        <p>尚無學生資料，請先從上方新增第一位同學</p>
      </div>
    {:else if filteredStudents.length === 0}
      <div class="empty-state">
        <p>找不到符合「{searchQuery}」的學生</p>
      </div>
    {:else}
      <table>
        <thead>
          <tr>
            <th style="width: 84px;">座號</th>
            <th>姓名</th>
            <th style="width: 120px;">值日輪替</th>
            <th style="width: 120px;">抬餐輪替</th>
            <th style="width: 80px; text-align: right;">操作</th>
          </tr>
        </thead>
        <tbody>
          {#each filteredStudents as student}
            <tr>
              <td>
                <span class="seat-badge">{student.seat_number}</span>
              </td>
              <td class="name-cell">{student.name}</td>
              <td>
                <button
                  class="toggle-pill"
                  class:on={student.duty_enabled}
                  on:click={() => handleToggleDuty(student.seat_number)}
                >
                  <span class="dot"></span>
                  {student.duty_enabled ? '參與' : '暫停'}
                </button>
              </td>
              <td>
                <button
                  class="toggle-pill"
                  class:on={student.lunch_enabled}
                  on:click={() => handleToggleLunch(student.seat_number)}
                >
                  <span class="dot"></span>
                  {student.lunch_enabled ? '參與' : '暫停'}
                </button>
              </td>
              <td style="text-align: right;">
                <button
                  class="btn-icon delete-btn"
                  title="刪除學生"
                  on:click={() => handleDelete(student.seat_number)}
                >
                  <Trash2 size={15} />
                </button>
              </td>
            </tr>
          {/each}
        </tbody>
      </table>
    {/if}
  </div>
</div>

<style>
  .stats-row {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
  }

  .stat-pill {
    font-size: 12.5px;
    color: var(--text-secondary);
    background: var(--bg-secondary);
    border: 1px solid var(--border);
    padding: 5px 12px;
    border-radius: 999px;
    font-variant-numeric: tabular-nums;
  }

  .stat-pill strong {
    color: var(--text-primary);
    font-weight: 700;
  }

  .stat-pill.accent {
    background: var(--accent-soft);
    border-color: var(--accent-border);
    color: var(--accent);
  }
  .stat-pill.accent strong { color: var(--accent); }

  .stat-pill.amber {
    background: var(--warning-soft);
    border-color: var(--warning-border);
    color: #b45309;
  }
  .stat-pill.amber strong { color: #b45309; }

  .toolbar-card {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 14px;
    padding: 14px 16px;
    flex-wrap: wrap;
  }

  .add-form {
    display: flex;
    align-items: center;
    gap: 8px;
    flex: 1;
    min-width: 280px;
  }

  .seat-input {
    width: 84px;
    flex-shrink: 0;
  }

  .name-input {
    flex: 1;
    max-width: 240px;
  }

  .search-box {
    position: relative;
    display: flex;
    align-items: center;
    width: 210px;
  }

  .search-box :global(.search-icon) {
    position: absolute;
    left: 11px;
    color: var(--text-tertiary);
    pointer-events: none;
  }

  .search-input {
    width: 100%;
    padding-left: 33px;
    background: var(--bg-subtle);
  }

  .error-msg {
    color: var(--danger);
    font-size: 12.5px;
    font-weight: 500;
    margin-top: 8px;
    padding-left: 4px;
  }

  .list-card {
    margin-top: 16px;
    padding: 0;
    overflow: hidden;
  }

  .seat-badge {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-width: 30px;
    height: 26px;
    padding: 0 8px;
    border-radius: 8px;
    background: var(--bg-muted);
    color: var(--text-primary);
    font-size: 12.5px;
    font-weight: 700;
    font-variant-numeric: tabular-nums;
  }

  .name-cell {
    font-weight: 600;
    font-size: 14px;
    color: var(--text-primary);
  }

  .toggle-pill {
    padding: 4px 11px;
    border-radius: 999px;
    font-size: 12px;
    font-weight: 600;
    background: var(--bg-muted);
    color: var(--text-secondary);
    border: 1px solid transparent;
  }

  .toggle-pill:hover {
    border-color: var(--border-strong);
  }

  .toggle-pill .dot {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: var(--text-tertiary);
  }

  .toggle-pill.on {
    background: var(--success-soft);
    color: var(--success);
    border-color: var(--success-border);
  }

  .toggle-pill.on .dot {
    background: var(--success-bright);
  }

  .delete-btn {
    color: var(--text-tertiary);
  }

  .delete-btn:hover {
    background: var(--danger-soft);
    color: var(--danger);
  }
</style>
