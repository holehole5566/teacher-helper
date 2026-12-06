<script lang="ts">
  import { draftGuard, markDraftSaved } from '../../stores/draft';
  import { onMount } from 'svelte';
  import { GetSettings, SaveSettings, GetCurrentVersion, CheckForUpdate, DoUpdate } from '../../../../wailsjs/go/main/App';
  import { verifyAndRun } from '../../stores/auth';
  import { Save, Check, RefreshCw, Download } from 'lucide-svelte';

  let ready = false;
  let discordWebhook = '';
  let saved = false;

  let currentVersion = '';
  let updateStatus: 'idle' | 'checking' | 'available' | 'updating' | 'upToDate' | 'error' = 'idle';
  let latestVersion = '';
  let updateError = '';

  async function loadSettings() {
    const s = await GetSettings();
    discordWebhook = s.discord_webhook || '';
    currentVersion = await GetCurrentVersion();
  }

  async function handleSave() {
    try {
      await verifyAndRun(async () => {
        const current = await GetSettings();
        await SaveSettings(Object.assign(current, {
          discord_webhook: discordWebhook,
        }));
      }, '儲存系統設定');
      markDraftSaved();
      saved = true;
      setTimeout(() => { saved = false; }, 2200);
    } catch (e: any) {
      if (e.message !== '驗證失敗或已取消') {
        alert('儲存失敗: ' + e.message);
      }
    }
  }

  async function checkUpdate() {
    updateStatus = 'checking';
    updateError = '';
    try {
      const result = await CheckForUpdate();
      if (result.has_update) {
        updateStatus = 'available';
        latestVersion = result.latest_version;
      } else {
        updateStatus = 'upToDate';
      }
    } catch (e: any) {
      updateStatus = 'error';
      updateError = e?.message || '檢查更新失敗';
    }
  }

  async function doUpdate() {
    updateStatus = 'updating';
    try {
      await DoUpdate();
    } catch (e: any) {
      updateStatus = 'error';
      updateError = e?.message || '更新失敗';
    }
  }

  onMount(() => {
    loadSettings()
      .then(() => { ready = true; })
      .catch((e) => alert('載入失敗，請重新開啟此頁：' + e));
  });
</script>

<div class="settings-section" use:draftGuard={{ value: JSON.stringify(discordWebhook), ready, save: handleSave }}>
  <div class="section-head">
    <h3 class="section-title">系統與更新</h3>
    <p class="section-desc">設定異常回報通知並檢查軟體最新版本</p>
  </div>

  <div class="form-group">
    <label for="discord-webhook">Discord Webhook（選填，用於系統錯誤回報）</label>
    <input id="discord-webhook" type="text" bind:value={discordWebhook} placeholder="https://discord.com/api/webhooks/..." />
  </div>

  <div class="form-actions">
    <button class="btn-primary save-btn" on:click={handleSave}>
      <Save size={15} />
      儲存設定
    </button>
    {#if saved}
      <span class="save-ok"><Check size={15} /> 已儲存</span>
    {/if}
  </div>

  <div class="divider"></div>

  <div class="update-section">
    <h4 class="subsection-title">軟體版本與更新</h4>
    <div class="update-card">
      <div class="update-info">
        <span class="version-label">目前版本</span>
        <span class="version-badge">{currentVersion || '…'}</span>
      </div>
      <div class="update-actions">
        {#if updateStatus === 'idle'}
          <button class="btn-outline btn-sm" on:click={checkUpdate}>
            <RefreshCw size={13} />
            檢查更新
          </button>
        {:else if updateStatus === 'checking'}
          <span class="update-msg">檢查中…</span>
        {:else if updateStatus === 'upToDate'}
          <span class="badge badge-success">已是最新版本</span>
          <button class="btn-outline btn-sm" on:click={checkUpdate}>重新檢查</button>
        {:else if updateStatus === 'available'}
          <span class="badge badge-accent">新版本 {latestVersion}</span>
          <button class="btn-primary btn-sm" on:click={doUpdate}>
            <Download size={13} />
            立即更新
          </button>
        {:else if updateStatus === 'updating'}
          <span class="update-msg">更新中，請稍候…</span>
        {:else if updateStatus === 'error'}
          <span class="update-msg update-err">{updateError}</span>
          <button class="btn-outline btn-sm" on:click={checkUpdate}>重試</button>
        {/if}
      </div>
    </div>
  </div>
</div>

<style>
  .settings-section {
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  .section-head {
    padding-bottom: 12px;
    border-bottom: 1px solid var(--border);
  }

  .section-title {
    font-size: 16px;
    font-weight: 700;
    margin: 0;
  }

  .section-desc {
    font-size: 12.5px;
    color: var(--text-secondary);
    margin-top: 2px;
  }

  .form-actions {
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .save-btn {
    padding: 9px 22px;
    font-size: 13.5px;
    font-weight: 600;
  }

  .divider {
    height: 1px;
    background: var(--border);
    margin: 4px 0;
  }

  .update-section {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .subsection-title {
    font-size: 14px;
    font-weight: 700;
    margin: 0;
  }

  .update-card {
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: var(--bg-subtle);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 14px 16px;
    gap: 16px;
    flex-wrap: wrap;
  }

  .update-info {
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .version-label {
    font-size: 13px;
    color: var(--text-secondary);
  }

  .version-badge {
    font-size: 12.5px;
    font-weight: 700;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    background: var(--bg-secondary);
    border: 1px solid var(--border);
    padding: 3px 10px;
    border-radius: 8px;
    color: var(--text-primary);
  }

  .update-actions {
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .update-msg {
    font-size: 13px;
    color: var(--text-secondary);
  }

  .update-err {
    color: var(--danger);
    font-weight: 500;
  }
</style>
