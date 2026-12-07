<script lang="ts">
  import { onMount } from 'svelte';
  import { GetStudents, AddStudent, DeleteStudent, ToggleDuty, ToggleLunch, ReportError } from '../../../wailsjs/go/main/App';
  import { verifyAndRun } from '../stores/auth';
  import { Plus, Trash2 } from 'lucide-svelte';

  let students: any[] = [];
  let newSeat = '';
  let newName = '';
  let errorMsg = '';

  $: dutyCount = students.filter((s) => s.duty_enabled).length;
  $: lunchCount = students.filter((s) => s.lunch_enabled).length;

  async function loadStudents() {
    students = await GetStudents();
  }

  async function handleAdd() {
    errorMsg = '';
    const seat = parseInt(newSeat);
    const name = newName.trim();
    if (!seat || !name) {
      errorMsg = '請輸入座號和姓名';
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
    const student = students.find((s) => s.seat_number === seatNumber);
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
  <div class="page-container">
    <div class="page-header-bar">
      <div class="page-title-group">
        <h2 class="page-title">學生管理</h2>
        <p class="page-subtitle">管理全班座號與姓名，點擊狀態徽章可切換是否參與值日與抬餐輪替。</p>
      </div>
      <div class="stats-pills">
        <span class="badge badge-muted">全班 {students.length} 人</span>
        <span class="badge badge-accent">值日 {dutyCount} 人</span>
        <span class="badge badge-success">抬餐 {lunchCount} 人</span>
      </div>
    </div>

    <div class="card add-section">
      <form class="inline-form" on:submit|preventDefault={handleAdd}>
        <input
          type="number"
          placeholder="座號"
          aria-label="學生座號"
          bind:value={newSeat}
          min="1"
          class="seat-field"
        />
        <input
          type="text"
          placeholder="輸入學生姓名"
          aria-label="學生姓名"
          bind:value={newName}
        />
        <button type="submit" class="btn-primary">
          <Plus size={15} /> 新增學生
        </button>
      </form>
      {#if errorMsg}
        <p class="error-msg" role="alert">{errorMsg}</p>
      {/if}
    </div>

    <div class="card list-card">
      {#if students.length === 0}
        <div class="empty-state">尚無學生，請先從上方新增學生座號與姓名。</div>
      {:else}
        <!-- svelte-ignore a11y-no-noninteractive-tabindex -->
        <div class="table-wrapper" tabindex="0" role="group" aria-label="學生名單，可左右捲動">
          <table>
            <thead>
              <tr>
                <th style="width: 84px;">座號</th>
                <th>姓名</th>
                <th style="width: 110px;">參與值日</th>
                <th style="width: 110px;">參與抬餐</th>
                <th style="width: 120px; text-align: right;">操作</th>
              </tr>
            </thead>
            <tbody>
              {#each students as student}
                <tr>
                  <td class="seat-col">{student.seat_number} 號</td>
                  <td class="name-col">{student.name}</td>
                  <td>
                    <button
                      type="button"
                      class="badge toggle-pill"
                      class:badge-success={student.duty_enabled}
                      class:badge-muted={!student.duty_enabled}
                      on:click={() => handleToggleDuty(student.seat_number)}
                    >
                      {student.duty_enabled ? '已啟用' : '已停用'}
                    </button>
                  </td>
                  <td>
                    <button
                      type="button"
                      class="badge toggle-pill"
                      class:badge-success={student.lunch_enabled}
                      class:badge-muted={!student.lunch_enabled}
                      on:click={() => handleToggleLunch(student.seat_number)}
                    >
                      {student.lunch_enabled ? '已啟用' : '已停用'}
                    </button>
                  </td>
                  <td style="text-align: right;">
                    <button
                      type="button"
                      class="btn-outline btn-sm del-btn"
                      on:click={() => handleDelete(student.seat_number)}
                    >
                      <Trash2 size={14} /> 刪除
                    </button>
                  </td>
                </tr>
              {/each}
            </tbody>
          </table>
        </div>
      {/if}
    </div>
  </div>
</div>

<style>
  .stats-pills {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
  }
  .add-section {
    max-width: 680px;
  }
  .seat-field {
    width: 100px;
    flex: none !important;
  }
  .list-card {
    margin-top: 16px;
  }
  .error-msg {
    color: var(--danger);
    font-size: calc(var(--ui-font, 14px) * 13 / 14);
    font-weight: 600;
    margin-top: 10px;
  }
  .seat-col {
    font-weight: 700;
    color: var(--text-secondary);
    font-variant-numeric: tabular-nums;
  }
  .name-col {
    font-weight: 700;
    color: var(--text-primary);
  }
  .toggle-pill {
    min-height: 30px;
    padding: 4px 12px;
    cursor: pointer;
  }
  .del-btn {
    color: var(--danger);
    border-color: var(--danger-border);
  }
  .del-btn:hover {
    background: var(--danger-bg);
  }
  table { min-width: 34em; }
  td { overflow-wrap: anywhere; }
</style>
