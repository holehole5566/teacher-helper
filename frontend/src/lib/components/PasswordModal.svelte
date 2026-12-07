<script lang="ts">
  import {
    showPrompt,
    promptTitle,
    isSetupMode,
    errorMsg,
    hasPassword,
    submitPassword,
    cancelPrompt,
  } from '../stores/auth';
  import { X, EyeOff, Eye, TriangleAlert } from 'lucide-svelte';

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
    <div class="modal-card" role="dialog" aria-modal="true" aria-label={$promptTitle}>
      <div class="modal-header">
        <h3>{$promptTitle}</h3>
        {#if $hasPassword}
          <button type="button" class="btn-icon close-btn" aria-label="關閉" on:click={handleCancel}>
            <X size={18} />
          </button>
        {/if}
      </div>

      <form on:submit={handleSubmit} class="modal-body">
        {#if $isSetupMode}
          <p class="modal-desc">
            首次使用或未設定密碼，請先設定管理員密碼。此密碼將用於保護後續所有寫入與修改操作。
          </p>
        {:else}
          <p class="modal-desc">
            此為寫入設定操作，請輸入管理員密碼以確認儲存。
          </p>
        {/if}

        <div class="input-wrapper">
          <input
            use:focusInput
            type={showPassword ? 'text' : 'password'}
            placeholder={$isSetupMode ? '請輸入新密碼' : '請輸入密碼'}
            value={passwordInput}
            on:input={(e) => (passwordInput = e.currentTarget.value)}
            class="password-input"
            autocomplete="current-password"
          />
          <button
            type="button"
            class="toggle-visible"
            on:click={() => (showPassword = !showPassword)}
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
          <div class="error-banner" role="alert">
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
    background: rgba(24, 32, 38, 0.45);
    backdrop-filter: blur(8px);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 16px;
  }

  .modal-card {
    background: var(--bg-secondary);
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-lg);
    width: min(400px, 100%);
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }

  .modal-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 16px 20px;
    border-bottom: 1px solid var(--border);
  }

  .modal-header h3 {
    font-size: 16px;
    font-weight: 700;
    color: var(--text-primary);
  }

  .modal-body {
    padding: 20px;
    display: flex;
    flex-direction: column;
    gap: 14px;
  }

  .modal-desc {
    font-size: 13.5px;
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
    height: 44px;
    padding: 10px 44px 10px 14px;
    font-size: 14px;
    background: var(--bg-primary);
  }
  .password-input:focus {
    background: #ffffff;
  }

  .toggle-visible {
    position: absolute;
    right: 6px;
    background: transparent;
    border: none;
    min-height: 32px;
    min-width: 32px;
    padding: 6px;
    border-radius: 7px;
    color: var(--text-secondary);
  }
  .toggle-visible:hover {
    background: var(--bg-subtle);
    color: var(--text-primary);
  }

  .error-banner {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 10px 12px;
    background: var(--danger-bg);
    border: 1px solid var(--danger-border);
    border-radius: var(--radius-sm);
    color: var(--danger);
    font-size: 13px;
    font-weight: 600;
  }

  .error-icon {
    display: inline-flex;
    align-items: center;
  }

  .remember-label {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 13.5px;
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
    gap: 10px;
    margin-top: 6px;
  }
</style>
