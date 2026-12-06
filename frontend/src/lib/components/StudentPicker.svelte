<script lang="ts">
  import { X, Search } from 'lucide-svelte';

  export let students: Array<{ seat_number: number; name: string }> = [];
  export let onPick: (student: { seat_number: number; name: string }) => void = () => {};
  export let onClose: () => void = () => {};

  let query = '';

  $: filtered = query.trim()
    ? students.filter(s => {
        const q = query.trim().toLowerCase();
        return String(s.seat_number).includes(q) || s.name.toLowerCase().includes(q);
      })
    : students;

  function handleKeydown(e: KeyboardEvent) {
    if (e.key === 'Escape') onClose();
  }
</script>

<svelte:window on:keydown={handleKeydown} />

<!-- svelte-ignore a11y-click-events-have-key-events -->
<!-- svelte-ignore a11y-no-static-element-interactions -->
<div class="backdrop" on:click|self={onClose}>
  <div class="picker" role="dialog" aria-modal="true" aria-label="選擇替換學生">
    <div class="picker-header">
      <h3>選擇替換學生</h3>
      <button class="btn-icon" on:click={onClose} aria-label="關閉"><X size={18} /></button>
    </div>

    <div class="picker-search">
      <Search size={14} class="search-icon" />
      <input type="text" placeholder="搜尋座號或姓名…" bind:value={query} />
    </div>

    <div class="picker-list">
      {#each filtered as s}
        <button class="pick-item" on:click={() => onPick(s)}>
          <span class="seat">{s.seat_number}</span>
          <span class="name">{s.name}</span>
        </button>
      {:else}
        <div class="empty">找不到符合的學生</div>
      {/each}
    </div>
  </div>
</div>

<style>
  .backdrop {
    position: fixed;
    inset: 0;
    z-index: 1000;
    background: rgba(28, 25, 23, 0.42);
    backdrop-filter: blur(6px);
    display: flex;
    align-items: center;
    justify-content: center;
    animation: fadeIn 0.16s ease-out;
  }

  @keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
  }

  .picker {
    background: var(--bg-secondary);
    border: 1px solid var(--border);
    border-radius: 16px;
    box-shadow: var(--shadow-lg);
    width: min(400px, 92vw);
    max-height: 460px;
    display: flex;
    flex-direction: column;
    overflow: hidden;
    animation: popIn 0.2s var(--ease);
  }

  @keyframes popIn {
    from { opacity: 0; transform: translateY(8px) scale(0.97); }
    to { opacity: 1; transform: translateY(0) scale(1); }
  }

  .picker-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 15px 18px;
    border-bottom: 1px solid var(--border);
  }

  .picker-header h3 {
    font-size: 15px;
    font-weight: 700;
    color: var(--text-primary);
  }

  .picker-search {
    position: relative;
    padding: 12px 14px 4px;
    display: flex;
    align-items: center;
  }

  .picker-search :global(.search-icon) {
    position: absolute;
    left: 25px;
    color: var(--text-tertiary);
    pointer-events: none;
  }

  .picker-search input {
    width: 100%;
    padding-left: 32px;
    background: var(--bg-subtle);
  }

  .picker-list {
    overflow-y: auto;
    padding: 12px 14px 16px;
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(110px, 1fr));
    gap: 8px;
  }

  .pick-item {
    display: flex;
    align-items: center;
    justify-content: flex-start;
    gap: 7px;
    padding: 8px 10px;
    border-radius: 10px;
    background: var(--bg-subtle);
    border: 1px solid var(--border);
    font-size: 13px;
  }

  .pick-item:hover {
    background: var(--accent-soft);
    border-color: var(--accent-border);
  }

  .seat {
    min-width: 22px;
    height: 22px;
    padding: 0 5px;
    border-radius: 6px;
    background: var(--accent);
    color: #ffffff;
    font-weight: 700;
    font-size: 11px;
    font-variant-numeric: tabular-nums;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }

  .name {
    font-weight: 600;
    color: var(--text-primary);
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .empty {
    grid-column: 1 / -1;
    text-align: center;
    padding: 24px 0;
    color: var(--text-tertiary);
    font-size: 13px;
  }
</style>
