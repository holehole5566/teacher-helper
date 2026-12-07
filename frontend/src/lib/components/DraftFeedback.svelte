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
        if (event.shiftKey && document.activeElement === first) {
          event.preventDefault();
          last?.focus();
        }
        if (!event.shiftKey && document.activeElement === last) {
          event.preventDefault();
          first?.focus();
        }
      }
    }
    node.addEventListener('keydown', keydown);
    return {
      destroy() {
        node.removeEventListener('keydown', keydown);
        if (previous?.isConnected) previous.focus();
      },
    };
  }
</script>

{#if $dirty || $saving || $notice}
  <div class="feedback" role="status" aria-live="polite">
    {#if $saving}正在驗證／儲存，請稍候…{:else if $dirty}尚未儲存變更{:else}{$notice}{/if}
  </div>
{/if}

{#if $leavePrompt}
  <div class="backdrop">
    <section class="dialog" role="dialog" aria-modal="true" aria-labelledby="draft-title" use:focusDialog>
      <h2 id="draft-title">尚有未儲存的變更</h2>
      <p>離開此頁會遺失目前的修改內容，請問要如何處理？</p>
      <div class="buttons">
        <button class="btn-outline" data-cancel disabled={$saving} on:click={cancelNavigation}>繼續編輯</button>
        <button class="btn-danger" disabled={$saving} on:click={() => resolveNavigation(false)}>捨棄變更</button>
        <button class="btn-primary" disabled={$saving} on:click={() => resolveNavigation(true)}>
          {$saving ? '處理中…' : '儲存並離開'}
        </button>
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
    background: var(--bg-sidebar);
    color: #ffffff;
    padding: 10px 20px;
    border-radius: 999px;
    font-weight: 600;
    box-shadow: var(--shadow-lg);
    pointer-events: none;
  }
  .backdrop {
    position: fixed;
    inset: 0;
    z-index: 9800;
    background: rgba(24, 32, 38, 0.45);
    backdrop-filter: blur(6px);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 16px;
  }
  .dialog {
    width: min(460px, 92vw);
    background: var(--bg-secondary);
    border: 1px solid var(--border);
    padding: 24px;
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-lg);
  }
  h2 {
    font-size: 19px;
    font-weight: 700;
    margin-bottom: 10px;
    color: var(--text-primary);
  }
  p {
    color: var(--text-secondary);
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
