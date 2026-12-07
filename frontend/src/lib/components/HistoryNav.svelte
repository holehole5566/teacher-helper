<script lang="ts">
  import { ChevronLeft, ChevronRight } from 'lucide-svelte';
  export let dates: string[] = [];
  export let date = '';
  export let busy = false;
  export let compact = false;
  export let onChange: (date: string) => void;
  $: index = dates.indexOf(date);
</script>

<nav class="history-nav" class:compact aria-label="瀏覽最近七天">
  <div class="stepper">
    <button
      type="button"
      class="step-btn"
      disabled={busy || index < 0 || index >= dates.length - 1}
      on:click={() => onChange(dates[index + 1])}
      aria-label="前一天"
      title="前一天"
    >
      <ChevronLeft size={16} />
    </button>
    <select
      class="date-select"
      aria-label="選擇日期"
      value={date}
      disabled={busy}
      on:change={(e) => onChange(e.currentTarget.value)}
    >
      {#each dates as day}
        <option value={day}>{day}{day === dates[0] ? '（今天）' : ''}</option>
      {/each}
    </select>
    <button
      type="button"
      class="step-btn"
      disabled={busy || index <= 0}
      on:click={() => onChange(dates[index - 1])}
      aria-label="後一天"
      title="後一天"
    >
      <ChevronRight size={16} />
    </button>
  </div>
  {#if date && dates[0] && date !== dates[0]}
    <button
      type="button"
      class="btn-outline btn-sm today-btn"
      disabled={busy}
      on:click={() => onChange(dates[0])}
    >
      回到今天
    </button>
  {/if}
</nav>

<style>
  .history-nav {
    display: inline-flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 8px;
  }
  .stepper {
    display: inline-flex;
    align-items: center;
    background: var(--bg-secondary);
    border: 1px solid var(--border-strong);
    border-radius: var(--radius);
    padding: 2px;
    box-shadow: var(--shadow-sm);
  }
  .step-btn {
    min-height: 32px;
    min-width: 32px;
    padding: 4px 6px;
    border-radius: 7px;
    background: transparent;
    color: var(--text-primary);
  }
  .step-btn:hover:not(:disabled) {
    background: var(--bg-subtle);
  }
  .date-select {
    border: none;
    background: transparent;
    min-height: 32px !important;
    padding: 4px 8px;
    font-weight: 600;
    font-size: calc(var(--ui-font, 14px) * 13 / 14);
    font-variant-numeric: tabular-nums;
    cursor: pointer;
    box-shadow: none !important;
  }
  .today-btn {
    border-color: var(--accent-border);
    color: var(--accent);
    background: var(--accent-soft);
  }
  .today-btn:hover:not(:disabled) {
    background: #d5ebf0;
  }
  .compact .stepper {
    background: var(--bg-subtle);
    border-color: var(--border);
    box-shadow: none;
  }
</style>
