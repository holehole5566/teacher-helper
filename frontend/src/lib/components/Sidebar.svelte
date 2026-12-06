<script lang="ts">
  import {
    ClipboardList,
    BookOpen,
    Users,
    Settings,
    Calendar,
    FileText,
    Monitor,
    Download,
    GraduationCap
  } from 'lucide-svelte';

  export let currentPage: string;
  export let onNavigate: (page: string) => void;

  const iconMap: Record<string, any> = {
    ClipboardList,
    BookOpen,
    Users,
    Settings,
    Calendar,
    FileText,
    Monitor,
    Download
  };

  const navGroups = [
    {
      label: '每日課務',
      items: [
        { id: 'home', label: '今日總覽', icon: 'ClipboardList' },
        { id: 'missingHomework', label: '作業未交', icon: 'FileText' },
        { id: 'timetable', label: '課表設定', icon: 'BookOpen' }
      ]
    },
    {
      label: '班級管理',
      items: [
        { id: 'students', label: '學生名單', icon: 'Users' },
        { id: 'holidays', label: '假期管理', icon: 'Calendar' },
        { id: 'settings', label: '系統設定', icon: 'Settings' }
      ]
    }
  ];
</script>

<aside class="sidebar">
  <div class="sidebar-header">
    <div class="brand-mark">
      <GraduationCap size={20} />
    </div>
    <div class="brand-text">
      <h1 class="sidebar-title">值日生助手</h1>
      <p class="sidebar-subtitle">班級日常排程工具</p>
    </div>
  </div>

  <nav class="sidebar-nav">
    {#each navGroups as group}
      <div class="nav-group">
        <span class="nav-group-label">{group.label}</span>
        {#each group.items as item}
          <button
            class="nav-item"
            class:active={currentPage === item.id}
            on:click={() => onNavigate(item.id)}
          >
            <span class="nav-icon">
              <svelte:component this={iconMap[item.icon]} size={17} />
            </span>
            <span class="nav-label">{item.label}</span>
          </button>
        {/each}
      </div>
    {/each}
  </nav>

  <div class="sidebar-footer">
    <button class="footer-action display-btn" on:click={() => onNavigate('display')}>
      <span class="nav-icon"><Monitor size={16} /></span>
      <span class="nav-label">全螢幕展示模式</span>
    </button>
    <button class="footer-action export-btn" on:click={() => onNavigate('export')}>
      <span class="nav-icon"><Download size={16} /></span>
      <span class="nav-label">匯出 90 天排程 CSV</span>
    </button>
  </div>
</aside>

<style>
  .sidebar {
    width: 224px;
    min-width: 224px;
    background: var(--bg-sidebar);
    border-right: 1px solid var(--border);
    display: flex;
    flex-direction: column;
    height: 100%;
    user-select: none;
  }

  .sidebar-header {
    display: flex;
    align-items: center;
    gap: 11px;
    padding: 20px 18px 18px;
    border-bottom: 1px solid var(--border);
  }

  .brand-mark {
    width: 36px;
    height: 36px;
    border-radius: 10px;
    background: linear-gradient(135deg, #0f766e 0%, #14b8a6 100%);
    color: #ffffff;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    box-shadow: 0 2px 8px rgba(15, 118, 110, 0.25);
  }

  .brand-text {
    min-width: 0;
  }

  .sidebar-title {
    color: var(--text-primary);
    font-size: 15px;
    font-weight: 700;
    letter-spacing: -0.01em;
    line-height: 1.25;
  }

  .sidebar-subtitle {
    color: var(--text-tertiary);
    font-size: 11px;
    margin-top: 2px;
  }

  .sidebar-nav {
    flex: 1;
    padding: 14px 12px;
    display: flex;
    flex-direction: column;
    gap: 18px;
    overflow-y: auto;
  }

  .nav-group {
    display: flex;
    flex-direction: column;
    gap: 3px;
  }

  .nav-group-label {
    font-size: 11px;
    font-weight: 600;
    color: var(--text-tertiary);
    letter-spacing: 0.05em;
    padding: 0 10px 4px;
  }

  .nav-item {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: flex-start;
    gap: 10px;
    width: 100%;
    padding: 9px 12px;
    border-radius: 10px;
    background: transparent;
    color: var(--text-sidebar);
    font-size: 13.5px;
    font-weight: 500;
    text-align: left;
  }

  .nav-item:hover {
    background: var(--bg-sidebar-hover);
    color: var(--text-primary);
  }

  .nav-item.active {
    background: var(--bg-sidebar-active);
    color: var(--text-sidebar-active);
    font-weight: 600;
  }

  .nav-item.active::before {
    content: '';
    position: absolute;
    left: 0;
    top: 8px;
    bottom: 8px;
    width: 3px;
    border-radius: 0 3px 3px 0;
    background: var(--accent);
  }

  .nav-icon {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 18px;
    flex-shrink: 0;
  }

  .sidebar-footer {
    padding: 12px;
    border-top: 1px solid var(--border);
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  .footer-action {
    display: flex;
    align-items: center;
    justify-content: flex-start;
    gap: 9px;
    width: 100%;
    padding: 9px 12px;
    border-radius: 10px;
    font-size: 13px;
    font-weight: 600;
  }

  .display-btn {
    background: var(--accent);
    color: #ffffff;
    box-shadow: 0 1px 3px rgba(15, 118, 110, 0.22);
  }

  .display-btn:hover {
    background: var(--accent-hover);
  }

  .export-btn {
    background: var(--bg-secondary);
    color: var(--text-secondary);
    border: 1px solid var(--border);
    font-weight: 500;
  }

  .export-btn:hover {
    background: var(--bg-sidebar-hover);
    color: var(--text-primary);
    border-color: var(--border-strong);
  }
</style>
