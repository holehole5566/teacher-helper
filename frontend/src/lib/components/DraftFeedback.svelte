<script lang="ts">
  import { dirty, saving, notice, leavePrompt, cancelNavigation, resolveNavigation } from '../stores/draft';

  function focusDialog(node: HTMLElement) {
    const previous = document.activeElement as HTMLElement | null;
    const cancel = node.querySelector<HTMLButtonElement>('[data-cancel]');
    cancel?.focus();
    function keydown(event: KeyboardEvent) {
      if (event.key === 'Escape' && !$saving) {
        event.preventDefault();
        event.stopPropagation();
        cancelNavigation();
      }
      if (event.key === 'Tab') {
        const buttons = Array.from(node.querySelectorAll<HTMLButtonElement>('button:not(:disabled)'));
        const first = buttons[0];
        const last = buttons[buttons.length - 1];
        if (event.shiftKey && document.activeElement === first) { event.preventDefault(); last?.focus(); }
        if (!event.shiftKey && document.activeElement === last) { event.preventDefault(); first?.focus(); }
      }
    }
    node.addEventListener('keydown', keydown);
    return { destroy() { node.removeEventListener('keydown', keydown); if (previous?.isConnected) previous.focus(); } };
  }
</script>

{#if $dirty || $saving || $notice}
  <div class="feedback" role="status" aria-live="polite">
    <span class="status-dot" class:saving={$saving}></span>
    {#if $saving}正在驗證／儲存，請稍候…{:else if $dirty}尚未儲存變更{:else}{$notice}{/if}
  </div>
{/if}

{#if $leavePrompt}
  <div class="backdrop">
    <section class="dialog" role="dialog" aria-modal="true" aria-labelledby="draft-title" use:focusDialog>
      <h2 id="draft-title">尚有未儲存的變更</h2>
      <p>離開此頁將會遺失目前的修改內容，是否要先儲存？</p>
      <div class="buttons">
        <button class="btn-outline" data-cancel disabled={$saving} on:click={cancelNavigation}>留在頁面</button>
        <button class="btn-danger-soft" disabled={$saving} on:click={() => resolveNavigation(false)}>捨棄變更</button>
        <button class="btn-primary" disabled={$saving} on:click={() => resolveNavigation(true)}>{$saving ? '處理中…' : '儲存並離開'}</button>
      </div>
    </section>
  </div>
{/if}

<style>
  .feedback {
    position: fixed;
    bottom: 18px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 9500;
    background: #1c1917;
    color: #ffffff;
    padding: 9px 18px;
    border-radius: 999px;
    font-size: 13px;
    font-weight: 500;
    display: inline-flex;
    align-items: center;
    gap: 8px;
    box-shadow: var(--shadow-lg);
    pointer-events: none;
  }

  .status-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: #f59e0b;
  }

  .status-dot.saving {
    background: #2dd4bf;
  }

  .backdrop {
    position: fixed;
    inset: 0;
    z-index: 9800;
    background: rgba(28, 25, 23, 0.45);
    backdrop-filter: blur(6px);
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .dialog {
    width: min(440px, 92vw);
    background: var(--bg-secondary);
    border: 1px solid var(--border);
    padding: 24px;
    border-radius: 16px;
    box-shadow: var(--shadow-lg);
  }

  h2 {
    font-size: 17px;
    font-weight: 700;
    margin-bottom: 8px;
    color: var(--text-primary);
  }

  p {
    color: var(--text-secondary);
    font-size: 13.5px;
    margin-bottom: 22px;
    line-height: 1.6;
  }

  .buttons {
    display: flex;
    justify-content: flex-end;
    flex-wrap: wrap;
    gap: 8px;
  }
</style>
