<script lang="ts">
  import {
    showPrompt,
    promptTitle,
    isSetupMode,
    errorMsg,
    hasPassword,
    submitPassword,
    cancelPrompt
  } from '../stores/auth';
  import { X, EyeOff, Eye, TriangleAlert, ShieldCheck } from 'lucide-svelte';

  let passwordInput = '';
  let showPassword = false;
  let rememberMe = false;

  function focusInput(node: HTMLInputElement) {
    node.focus();
  }

  function handleSubmit(e: Event) {
    e.preventDefault();
    submitPassword(passwordInput, rememberMe);
    passwordInput = '';
  }

  function handleCancel() {
    cancelPrompt();
    passwordInput = '';
  }
</script>

{#if $showPrompt}
  <!-- svelte-ignore a11y-click-events-have-key-events -->
  <!-- svelte-ignore a11y-no-static-element-interactions -->
  <div class="backdrop" on:click|self={$hasPassword ? handleCancel : null}>
    <div class="modal-card" role="dialog" aria-modal="true">
      <div class="modal-header">
        <div class="title-wrap">
          <span class="shield-badge"><ShieldCheck size={16} /></span>
          <h3>{$promptTitle}</h3>
        </div>
        {#if $hasPassword}
          <button class="btn-icon close-btn" on:click={handleCancel} aria-label="關閉"><X size={18} /></button>
        {/if}
      </div>

      <form on:submit={handleSubmit} class="modal-body">
        {#if $isSetupMode}
          <p class="modal-desc">
            首次使用或未設定密碼，請先設定管理員密碼。此密碼將用於保護後續所有寫入與修改操作。
          </p>
        {:else}
          <p class="modal-desc">
            此為敏感寫入操作，請輸入管理員密碼以確認儲存。
          </p>
        {/if}

        <div class="input-wrapper">
          <input
            use:focusInput
            type={showPassword ? 'text' : 'password'}
            placeholder={$isSetupMode ? '請輸入新密碼' : '請輸入密碼'}
            value={passwordInput}
            on:input={e => passwordInput = e.currentTarget.value}
            class="password-input"
            autocomplete="current-password"
          />
          <button
            type="button"
            class="toggle-visible"
            on:click={() => showPassword = !showPassword}
            aria-label={showPassword ? '隱藏密碼' : '顯示密碼'}
            title={showPassword ? '隱藏密碼' : '顯示密碼'}
            tabindex="-1"
          >
            {#if showPassword}
              <Eye size={18} />
            {:else}
              <EyeOff size={18} />
            {/if}
          </button>
        </div>

        {#if $errorMsg}
          <div class="error-banner">
            <span class="error-icon"><TriangleAlert size={16} /></span>
            <span class="error-text">{$errorMsg}</span>
          </div>
        {/if}

        {#if !$isSetupMode}
          <label class="remember-label">
            <input type="checkbox" bind:checked={rememberMe} />
            <span>在接下來 5 分鐘內記住此密碼</span>
          </label>
        {/if}

        <div class="modal-footer">
          {#if $hasPassword}
            <button type="button" class="btn-outline" on:click={handleCancel}>取消</button>
          {/if}
          <button type="submit" class="btn-primary">
            {$isSetupMode ? '設定並啟用' : '確認送出'}
          </button>
        </div>
      </form>
    </div>
  </div>
{/if}

<style>
  .backdrop {
    position: fixed;
    inset: 0;
    z-index: 9999;
    background: rgba(28, 25, 23, 0.45);
    backdrop-filter: blur(8px);
    display: flex;
    align-items: center;
    justify-content: center;
    animation: fadeIn 0.18s ease-out;
  }

  @keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
  }

  .modal-card {
    background: var(--bg-secondary);
    border: 1px solid var(--border);
    border-radius: 16px;
    box-shadow: var(--shadow-lg);
    width: 390px;
    max-width: 92vw;
    display: flex;
    flex-direction: column;
    overflow: hidden;
    animation: slideUp 0.22s var(--ease);
  }

  @keyframes slideUp {
    from { transform: translateY(12px) scale(0.98); opacity: 0; }
    to { transform: translateY(0) scale(1); opacity: 1; }
  }

  .modal-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 16px 20px;
    border-bottom: 1px solid var(--border);
  }

  .title-wrap {
    display: flex;
    align-items: center;
    gap: 9px;
  }

  .shield-badge {
    width: 28px;
    height: 28px;
    border-radius: 8px;
    background: var(--accent-soft);
    color: var(--accent);
    display: inline-flex;
    align-items: center;
    justify-content: center;
  }

  .modal-header h3 {
    font-size: 15.5px;
    font-weight: 700;
    color: var(--text-primary);
  }

  .close-btn {
    border-radius: 8px;
  }

  .modal-body {
    padding: 20px;
    display: flex;
    flex-direction: column;
    gap: 14px;
  }

  .modal-desc {
    font-size: 13px;
    color: var(--text-secondary);
    line-height: 1.6;
  }

  .input-wrapper {
    position: relative;
    display: flex;
    align-items: center;
  }

  .password-input {
    width: 100%;
    height: 42px;
    padding: 10px 44px 10px 14px;
    font-size: 14px;
    border-radius: 10px;
    background: var(--bg-subtle);
  }

  .password-input:focus {
    background: var(--bg-secondary);
  }

  .toggle-visible {
    position: absolute;
    right: 6px;
    background: transparent;
    padding: 7px;
    border-radius: 7px;
    color: var(--text-secondary);
  }

  .toggle-visible:hover {
    background: var(--bg-muted);
    color: var(--text-primary);
  }

  .error-banner {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 10px 12px;
    background: var(--danger-soft);
    border: 1px solid var(--danger-border);
    border-radius: 9px;
    color: var(--danger);
    font-size: 13px;
    font-weight: 500;
  }

  .error-icon {
    display: inline-flex;
    align-items: center;
  }

  .remember-label {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 13px;
    color: var(--text-secondary);
    cursor: pointer;
    user-select: none;
  }

  .remember-label input {
    cursor: pointer;
    width: 16px;
    height: 16px;
    accent-color: var(--accent);
  }

  .modal-footer {
    display: flex;
    justify-content: flex-end;
    gap: 8px;
    margin-top: 6px;
  }
</style>
