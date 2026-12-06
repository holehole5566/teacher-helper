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
    Wrench
  };

  const tabs = [
    { id: 'duty', label: '值日與抬餐', icon: 'ClipboardList' },
    { id: 'schedule', label: '課程時間', icon: 'Clock' },
    { id: 'music', label: '倒數音樂', icon: 'Music' },
    { id: 'system', label: '系統與更新', icon: 'Wrench' }
  ];
</script>

<div class="page">
  <div class="page-header-bar">
    <div class="page-title-group">
      <h2 class="page-title">系統設定</h2>
      <p class="page-subtitle">調整排程規則、節次時間、倒數音樂與系統通知</p>
    </div>
  </div>

  <div class="settings-layout">
    <div class="tab-bar" role="tablist">
      {#each tabs as tab}
        <button
          role="tab"
          aria-selected={activeTab === tab.id}
          class="tab-btn"
          class:active={activeTab === tab.id}
          on:click={() => {
            if (activeTab !== tab.id) requestNavigation(() => { activeTab = tab.id; });
          }}
        >
          <span class="tab-icon"><svelte:component this={iconMap[tab.icon]} size={15} /></span>
          <span class="tab-label">{tab.label}</span>
        </button>
      {/each}
    </div>

    <div class="card tab-content">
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

<style>
  .settings-layout {
    display: flex;
    flex-direction: column;
    gap: 16px;
    max-width: 740px;
  }

  .tab-bar {
    display: inline-flex;
    flex-wrap: wrap;
    gap: 4px;
    padding: 4px;
    background: var(--bg-muted);
    border-radius: 12px;
    align-self: flex-start;
  }

  .tab-btn {
    display: inline-flex;
    align-items: center;
    gap: 7px;
    padding: 8px 15px;
    border-radius: 9px;
    background: transparent;
    color: var(--text-secondary);
    font-size: 13px;
    font-weight: 600;
  }

  .tab-btn:hover {
    color: var(--text-primary);
  }

  .tab-btn.active {
    background: var(--bg-secondary);
    color: var(--accent);
    box-shadow: var(--shadow-xs);
  }

  .tab-icon {
    display: inline-flex;
    align-items: center;
  }

  .tab-content {
    padding: 24px 26px;
  }
</style>
