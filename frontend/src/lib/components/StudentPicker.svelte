<script lang="ts">
  import { X, Search } from 'lucide-svelte';

  export let students: Array<{ seat_number: number; name: string }> = [];
  export let onPick: (student: { seat_number: number; name: string }) => void = () => {};
  export let onClose: () => void = () => {};

  let query = '';

  $: filtered = query.trim()
    ? students.filter(
        (s) =>
          String(s.seat_number).includes(query.trim()) ||
          s.name.toLowerCase().includes(query.trim().toLowerCase())
      )
    : students;

  function handleKeydown(e: KeyboardEvent) {
    if (e.key === 'Escape') {
      e.stopPropagation();
      onClose();
    }
  }
</script>

<svelte:window on:keydown={handleKeydown} />

<!-- svelte-ignore a11y-click-events-have-key-events -->
<!-- svelte-ignore a11y-no-static-element-interactions -->
<div class="backdrop" on:click|self={onClose}>
  <div class="picker" role="dialog" aria-modal="true" aria-label="選擇替換學生">
    <div class="picker-header">
      <h3>選擇替換學生</h3>
      <button type="button" class="btn-icon" aria-label="關閉" on:click={onClose}><X size={18} /></button>
    </div>

    <div class="search-box">
      <Search size={15} class="search-icon" />
      <input
        type="text"
        bind:value={query}
        placeholder="輸入座號或姓名快速篩選…"
        aria-label="搜尋座號或姓名"
      />
    </div>

    <div class="picker-list">
      {#each filtered as s}
        <button type="button" class="pick-item" on:click={() => onPick(s)}>
          <span class="seat">{s.seat_number}號</span>
          <span class="name">{s.name}</span>
        </button>
      {:else}
        <p class="no-match">找不到符合「{query}」的學生</p>
      {/each}
    </div>
  </div>
</div>

<style>
  .backdrop {
    position: fixed;
    inset: 0;
    z-index: 1000;
    background: rgba(24, 32, 38, 0.42);
    backdrop-filter: blur(4px);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 16px;
  }
  .picker {
    background: var(--bg-secondary);
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-lg);
    width: min(460px, 100%);
    max-height: min(520px, 85dvh);
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }
  .picker-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 14px 18px;
    border-bottom: 1px solid var(--border);
  }
  .picker-header h3 {
    font-size: 16px;
    font-weight: 700;
  }
  .search-box {
    position: relative;
    display: flex;
    align-items: center;
    padding: 10px 14px;
    border-bottom: 1px solid var(--border);
    background: var(--bg-primary);
  }
  .search-box :global(.search-icon) {
    position: absolute;
    left: 24px;
    color: var(--text-secondary);
    pointer-events: none;
  }
  .search-box input {
    width: 100%;
    padding-left: 34px;
    min-height: 36px !important;
  }
  .picker-list {
    overflow-y: auto;
    padding: 12px;
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
    gap: 8px;
  }
  .pick-item {
    display: flex;
    align-items: center;
    justify-content: flex-start;
    gap: 6px;
    padding: 9px 12px;
    min-height: 42px;
    border-radius: var(--radius);
    background: var(--bg-primary);
    border: 1px solid var(--border);
    font-size: 14px;
    text-align: left;
  }
  .pick-item:hover {
    background: var(--accent-soft);
    border-color: var(--accent-border);
  }
  .seat {
    color: var(--accent);
    font-weight: 800;
    font-size: 12.5px;
    font-variant-numeric: tabular-nums;
    flex-shrink: 0;
  }
  .name {
    font-weight: 600;
    color: var(--text-primary);
    overflow-wrap: anywhere;
  }
  .no-match {
    grid-column: 1 / -1;
    text-align: center;
    padding: 20px;
    color: var(--text-secondary);
  }
</style>
