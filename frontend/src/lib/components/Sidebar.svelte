<script lang="ts">
  import {
    LayoutDashboard,
    NotebookPen,
    ClipboardCheck,
    GraduationCap,
    CalendarDays,
    Users,
    CalendarOff,
    Settings,
    Monitor,
    Download,
  } from 'lucide-svelte';

  export let currentPage: string;
  export let onNavigate: (page: string) => void;

  const iconMap: Record<string, any> = {
    LayoutDashboard,
    NotebookPen,
    ClipboardCheck,
    GraduationCap,
    CalendarDays,
    Users,
    CalendarOff,
    Settings,
  };

  const navGroups = [
    {
      label: '每日課堂',
      items: [
        { id: 'home', label: '今日總覽', icon: 'LayoutDashboard' },
        { id: 'contactBook', label: '聯絡簿', icon: 'NotebookPen' },
        { id: 'missingHomework', label: '作業未交', icon: 'ClipboardCheck' },
        { id: 'midterm', label: '期中考', icon: 'GraduationCap' },
      ],
    },
    {
      label: '班級管理',
      items: [
        { id: 'timetable', label: '課表設定', icon: 'CalendarDays' },
        { id: 'students', label: '學生管理', icon: 'Users' },
        { id: 'holidays', label: '假期管理', icon: 'CalendarOff' },
        { id: 'settings', label: '系統設定', icon: 'Settings' },
      ],
    },
  ];
</script>

<aside class="sidebar">
  <div class="sidebar-header">
    <div class="brand-mark" aria-hidden="true">班</div>
    <div class="brand-text">
      <h1 class="sidebar-title" aria-label="值日生助手">
        <span class="full-title">值日生助手</span>
        <span class="short-title" aria-hidden="true">值日</span>
      </h1>
      <p class="sidebar-subtitle">智慧教室看板</p>
    </div>
  </div>

  <nav class="sidebar-nav" aria-label="主導覽">
    {#each navGroups as group, gIdx}
      <div class="nav-group" class:with-divider={gIdx > 0}>
        <p class="nav-group-label">{group.label}</p>
        {#each group.items as item}
          <button
            class="nav-item"
            aria-label={item.label}
            aria-current={currentPage === item.id ? 'page' : undefined}
            title={item.label}
            class:active={currentPage === item.id}
            on:click={() => onNavigate(item.id)}
          >
            <span class="nav-icon"><svelte:component this={iconMap[item.icon]} size={18} /></span>
            <span class="nav-label">{item.label}</span>
          </button>
        {/each}
      </div>
    {/each}
  </nav>

  <div class="sidebar-footer">
    <button
      class="nav-item display-cta"
      aria-label="進入展示模式"
      title="投放到教室電子白板（全螢幕展示）"
      on:click={() => onNavigate('display')}
    >
      <span class="nav-icon"><Monitor size={18} /></span>
      <span class="nav-label">白板展示模式</span>
    </button>
    <button
      class="nav-item export-btn"
      aria-label="匯出排程 CSV"
      title="匯出未來 90 天排程 CSV"
      on:click={() => onNavigate('export')}
    >
      <span class="nav-icon"><Download size={18} /></span>
      <span class="nav-label">匯出排程</span>
    </button>
  </div>
</aside>

<style>
  .sidebar {
    width: clamp(200px, 16vw, 256px);
    min-width: 0;
    min-height: 0;
    overflow: hidden;
    background: var(--bg-sidebar);
    display: flex;
    flex-direction: column;
    height: 100%;
    user-select: none;
    border-right: 1px solid rgba(255, 255, 255, 0.06);
  }
  .sidebar-header {
    flex-shrink: 0;
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 20px 16px 16px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  }
  .brand-mark {
    width: 36px;
    height: 36px;
    border-radius: 10px;
    background: linear-gradient(135deg, #27879a 0%, #165361 100%);
    color: #ffffff;
    font-weight: 800;
    font-size: 16px;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.25);
  }
  .brand-text {
    min-width: 0;
  }
  .sidebar-title {
    color: var(--text-sidebar-active);
    font-size: calc(var(--ui-font, 14px) * 16 / 14);
    font-weight: 700;
    line-height: 1.25;
  }
  .short-title { display: none; }
  .sidebar-subtitle {
    color: var(--text-sidebar-muted);
    font-size: calc(var(--ui-font, 14px) * 11 / 14);
    margin-top: 2px;
  }

  .sidebar-nav {
    min-height: 0;
    overflow-y: auto;
    scrollbar-width: thin;
    flex: 1;
    padding: 12px 10px;
    display: flex;
    flex-direction: column;
    gap: 14px;
  }
  .nav-group {
    display: flex;
    flex-direction: column;
    gap: 3px;
  }
  .nav-group.with-divider {
    padding-top: 12px;
    border-top: 1px solid rgba(255, 255, 255, 0.07);
  }
  .nav-group-label {
    font-size: calc(var(--ui-font, 14px) * 11 / 14);
    font-weight: 700;
    letter-spacing: 0.08em;
    color: var(--text-sidebar-muted);
    padding: 0 12px 4px;
  }

  .nav-item {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: flex-start;
    gap: 10px;
    width: 100%;
    min-height: 40px;
    padding: 9px 12px;
    border-radius: 10px;
    background: transparent;
    color: var(--text-sidebar);
    font-size: calc(var(--ui-font, 14px) * 13.5 / 14);
    font-weight: 500;
    text-align: left;
    transition: background-color 0.15s ease, color 0.15s ease;
  }
  .nav-item:hover {
    background: var(--bg-sidebar-hover);
    color: var(--text-sidebar-active);
  }
  .nav-item.active {
    background: rgba(30, 107, 123, 0.28);
    color: var(--text-sidebar-active);
    font-weight: 700;
  }
  .nav-item.active::before {
    content: '';
    position: absolute;
    left: 0;
    top: 22%;
    bottom: 22%;
    width: 3.5px;
    border-radius: 0 4px 4px 0;
    background: #5fd1e6;
  }
  .nav-icon {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 1.4em;
    flex-shrink: 0;
  }

  .sidebar-footer {
    flex-shrink: 0;
    padding: 10px;
    display: flex;
    flex-direction: column;
    gap: 6px;
    border-top: 1px solid rgba(255, 255, 255, 0.08);
    background: rgba(0, 0, 0, 0.12);
  }
  .display-cta {
    background: var(--accent);
    color: #ffffff;
    font-weight: 700;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.22);
  }
  .display-cta:hover {
    background: #258093;
    color: #ffffff;
  }
  .export-btn {
    color: var(--text-sidebar-muted);
    min-height: 36px;
    padding: 7px 12px;
  }
  .export-btn:hover {
    color: var(--text-sidebar-active);
  }

  @media (max-width: 850px) {
    .sidebar { width: 72px; }
    .sidebar-header { justify-content: center; padding: 14px 6px; }
    .brand-text, .nav-group-label, .nav-label { display: none; }
    .nav-item { justify-content: center; padding: 11px 8px; min-height: 44px; }
  }
  @media (max-height: 520px) {
    .sidebar-header { padding: 10px 12px; }
    .sidebar-subtitle, .nav-group-label { display: none; }
    .nav-group.with-divider { padding-top: 6px; }
    .sidebar-nav { gap: 6px; padding: 6px 8px; }
    .nav-item { min-height: 34px; padding: 6px 10px; }
    .sidebar-footer { padding: 6px 8px; gap: 4px; }
  }
</style>
