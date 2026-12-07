<script lang="ts">
  import HomePage from '../pages/HomePage.svelte';
  import ContactBookPage from '../pages/ContactBookPage.svelte';
  import MidtermPage from '../pages/MidtermPage.svelte';
  import Clock from './Clock.svelte';
  import { LayoutDashboard, NotebookPen, GraduationCap, LogOut } from 'lucide-svelte';

  export let mode: 'home' | 'contact' | 'exam' = 'home';
  export let date = '';
  export let onDateChange: (date: string) => void = () => {};
  export let onModeChange: (mode: 'home' | 'contact' | 'exam') => void = () => {};
  export let onExit: () => void;

  const tabs: Array<{ id: 'home' | 'contact' | 'exam'; label: string; icon: any }> = [
    { id: 'home', label: '班級總覽', icon: LayoutDashboard },
    { id: 'contact', label: '聯絡簿', icon: NotebookPen },
    { id: 'exam', label: '期中考', icon: GraduationCap },
  ];
</script>

<div class="display">
  <header class="display-bar">
    <nav class="mode-switcher" aria-label="展示看板切換">
      {#each tabs as tab}
        <button
          type="button"
          class="mode-pill"
          class:active={mode === tab.id}
          aria-pressed={mode === tab.id}
          on:click={() => onModeChange(tab.id)}
        >
          <svelte:component this={tab.icon} size={18} />
          <span>{tab.label}</span>
        </button>
      {/each}
    </nav>

    <div class="bar-right">
      <div class="bar-clock">
        <Clock presentation />
      </div>
      <button type="button" class="btn-outline exit-btn" on:click={onExit} title="按 ESC 鍵結束展示">
        <LogOut size={16} />
        <span class="exit-label">結束展示</span>
        <kbd class="esc-key">ESC</kbd>
      </button>
    </div>
  </header>

  <div class="display-stage">
    {#if mode === 'exam'}
      <MidtermPage presentation initialDate={date} />
    {:else if mode === 'contact'}
      <ContactBookPage presentation initialDate={date} />
    {:else}
      <HomePage presentation selectedDate={date} {onDateChange} />
    {/if}
  </div>
</div>

<style>
  .display {
    position: fixed;
    inset: 0;
    z-index: 9000;
    background: var(--bg-primary);
    display: flex;
    flex-direction: column;
    gap: clamp(8px, 1.2dvh, 16px);
    padding: clamp(10px, 1.4dvh, 20px) clamp(14px, 2dvw, 32px);
    min-height: 0;
    overflow: hidden;
    color: var(--text-primary);
  }

  .display-bar {
    flex-shrink: 0;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    padding: clamp(6px, 0.9dvh, 12px) clamp(10px, 1.2dvw, 18px);
    background: var(--bg-secondary);
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow);
  }

  .mode-switcher {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    background: var(--bg-subtle);
    padding: 4px;
    border-radius: 12px;
    border: 1px solid var(--border);
  }

  .mode-pill {
    min-height: clamp(38px, 4.4dvh, 52px);
    padding: 6px clamp(12px, 1.2dvw, 22px);
    border-radius: 9px;
    background: transparent;
    color: var(--text-secondary);
    font-size: clamp(14px, 0.72rem + 0.45dvw, 22px);
    font-weight: 600;
    white-space: nowrap;
  }
  .mode-pill:hover {
    color: var(--text-primary);
    background: rgba(255, 255, 255, 0.65);
  }
  .mode-pill.active {
    background: var(--accent);
    color: #ffffff;
    box-shadow: var(--shadow-sm);
  }

  .bar-right {
    display: flex;
    align-items: center;
    gap: clamp(12px, 1.8dvw, 28px);
    min-width: 0;
  }

  .bar-clock {
    display: flex;
    align-items: center;
  }

  .exit-btn {
    min-height: clamp(38px, 4.4dvh, 48px);
    padding: 6px 14px;
    font-size: clamp(13px, 0.7rem + 0.25dvw, 17px);
    color: var(--text-secondary);
    white-space: nowrap;
  }
  .exit-btn:hover {
    color: var(--text-primary);
  }
  .esc-key {
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 0.78em;
    font-weight: 700;
    padding: 2px 6px;
    border-radius: 5px;
    background: var(--bg-subtle);
    border: 1px solid var(--border-strong);
    color: var(--text-secondary);
  }

  .display-stage {
    flex: 1;
    min-height: 0;
    min-width: 0;
    display: flex;
    overflow: hidden;
    container: workspace / size;
  }

  @media (max-width: 820px) {
    .display { padding: 10px; }
    .display-bar { flex-wrap: wrap; gap: 10px; }
    .esc-key { display: none; }
  }
  @media (max-width: 560px) {
    .exit-label { display: none; }
  }
</style>
