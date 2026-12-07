<script lang="ts">
  import DutySettings from '../components/settings/DutySettings.svelte';
  import ScheduleSettings from '../components/settings/ScheduleSettings.svelte';
  import MusicSettings from '../components/settings/MusicSettings.svelte';
  import SystemSettings from '../components/settings/SystemSettings.svelte';
  import { ClipboardList, Clock, Music, Wrench } from 'lucide-svelte';
  import { requestNavigation } from '../stores/draft';

  let activeTab = 'duty';

  const iconMap: Record<string, any> = {
    ClipboardList,
    Clock,
    Music,
    Wrench,
  };

  const tabs = [
    { id: 'duty', label: '值日 / 抬餐', icon: 'ClipboardList' },
    { id: 'schedule', label: '課程時間', icon: 'Clock' },
    { id: 'music', label: '倒數音樂', icon: 'Music' },
    { id: 'system', label: '系統與密碼', icon: 'Wrench' },
  ];
</script>

<div class="page">
  <div class="page-container">
    <div class="page-header-bar">
      <div class="page-title-group">
        <h2 class="page-title">系統設定</h2>
        <p class="page-subtitle">調整值日與抬餐規則、每節課開始時間、上課倒數音樂與管理員密碼。</p>
      </div>
    </div>

    <div class="settings-layout">
      <div class="tab-bar" role="tablist" aria-label="設定分類">
        {#each tabs as tab}
          <button
            role="tab"
            aria-selected={activeTab === tab.id}
            class="tab-btn"
            class:active={activeTab === tab.id}
            on:click={() => {
              if (activeTab !== tab.id)
                requestNavigation(() => {
                  activeTab = tab.id;
                });
            }}
          >
            <span class="tab-icon"><svelte:component this={iconMap[tab.icon]} size={16} /></span>
            <span class="tab-label">{tab.label}</span>
          </button>
        {/each}
      </div>

      <div class="tab-content card">
        {#if activeTab === 'duty'}
          <DutySettings />
        {:else if activeTab === 'schedule'}
          <ScheduleSettings />
        {:else if activeTab === 'music'}
          <MusicSettings />
        {:else if activeTab === 'system'}
          <SystemSettings />
        {/if}
      </div>
    </div>
  </div>
</div>

<style>
  .settings-layout {
    display: flex;
    flex-direction: column;
    gap: 14px;
    width: 100%;
    max-width: 1040px;
  }
  .tab-bar {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    padding: 5px;
    background: var(--bg-subtle);
    border: 1px solid var(--border);
    border-radius: 14px;
  }
  .tab-btn {
    flex: 1 1 140px;
    justify-content: center;
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 10px 16px;
    border-radius: 10px;
    background: transparent;
    color: var(--text-secondary);
    font-size: calc(var(--ui-font, 14px) * 14 / 14);
    font-weight: 600;
  }
  .tab-btn:hover {
    background: rgba(255, 255, 255, 0.7);
    color: var(--text-primary);
  }
  .tab-btn.active {
    background: var(--bg-secondary);
    color: var(--accent);
    box-shadow: var(--shadow-sm);
    border-color: var(--border);
  }
  .tab-icon {
    display: inline-flex;
    align-items: center;
  }
  .tab-content {
    padding: clamp(18px, 2vw, 32px);
  }
</style>
