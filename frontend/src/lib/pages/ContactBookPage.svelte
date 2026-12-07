<script lang="ts">
  import { onMount, onDestroy } from 'svelte';
  import { Plus, Trash2, ArrowUp, ArrowDown, Save, Monitor, Bell, NotebookPen } from 'lucide-svelte';
  import { GetDailyDates, GetDailyOverview, SaveContactBook } from '../../../wailsjs/go/main/App';
  import { draftGuard, markDraftSaved, requestNavigation, dirty, saving } from '../stores/draft';
  import HistoryNav from '../components/HistoryNav.svelte';

  export let presentation = false;
  export let initialDate = '';
  export let onDisplay: (date: string) => void = () => {};

  let dates: string[] = [];
  let date = '';
  let items: string[] = [];
  let legacyMorningReview = '';
  let nextDayReview = '';
  let ready = false;
  let loaded = false;
  let rolloverDates: string[] = [];
  let error = '';
  let clockInterval: ReturnType<typeof setInterval>;

  $: historical = date !== dates[0];
  $: draft = JSON.stringify({ date, items, nextDayReview });

  async function load(next: string) {
    ready = false;
    loaded = false;
    error = '';
    rolloverDates = [];
    date = next;
    items = [];
    legacyMorningReview = '';
    nextDayReview = '';
    try {
      const record = await GetDailyOverview(date);
      items = record.contact_items || [];
      legacyMorningReview = record.morning_review || '';
      nextDayReview = record.next_day_review || '';
      loaded = true;
    } catch (e) {
      error = String(e);
    } finally {
      ready = true;
    }
  }

  async function save() {
    if ($saving) return;
    saving.set(true);
    error = '';
    try {
      await SaveContactBook(
        date,
        items.filter((item) => item.trim()),
        legacyMorningReview,
        nextDayReview.trim()
      );
      markDraftSaved();
    } catch (e) {
      error = String(e);
      throw e;
    } finally {
      saving.set(false);
    }
  }

  function move(index: number, direction: number) {
    const next = [...items];
    [next[index], next[index + direction]] = [next[index + direction], next[index]];
    items = next;
  }

  function changeDate(next: string) {
    requestNavigation(() => {
      load(next);
    });
  }

  let checking = false;
  async function checkDate() {
    if (checking) return;
    checking = true;
    try {
      const next = await GetDailyDates();
      if (dates[0] !== next[0]) {
        if ($dirty) {
          rolloverDates = next;
          error = '日期已變更。請先複製需要的文字，再切換到今天；昨天的草稿無法儲存。';
          return;
        }
        const wasToday = date === dates[0];
        dates = next;
        if (wasToday || !dates.includes(date)) await load(dates[0]);
      }
    } finally {
      checking = false;
    }
  }

  onMount(() => {
    (async () => {
      try {
        dates = await GetDailyDates();
        await load(dates.includes(initialDate) ? initialDate : dates[0]);
      } catch (e) {
        error = String(e);
      }
    })();
    clockInterval = setInterval(() => {
      checkDate().catch(() => {});
    }, 10000);
  });

  onDestroy(() => clearInterval(clockInterval));
</script>

<div class="page adaptive-page contact-page" class:presentation>
  {#if presentation}
    <div class="pres-context-strip">
      <div class="pres-date-group">
        <span class="pres-date-text">{date} 聯絡簿</span>
        {#if historical}
          <span class="badge badge-muted">歷史快照・唯讀</span>
        {/if}
      </div>
      <HistoryNav {dates} {date} busy={!ready || $saving} compact onChange={changeDate} />
    </div>

    {#if error}<p class="error" role="alert">{error}</p>{/if}
    {#if !ready}
      <div class="empty-state">載入中…</div>
    {:else if !loaded}
      <div class="empty-state">
        此日期沒有可顯示的聯絡簿。
        <button class="btn-outline" on:click={() => load(date)}>重新載入</button>
      </div>
    {:else}
      <div class="pres-contact-grid" class:has-review={Boolean(nextDayReview)}>
        <section class="card pres-items-card" aria-label="今日聯絡事項">
          <div class="pres-card-header">
            <span class="icon-badge accent"><NotebookPen size={22} /></span>
            <h3>今日聯絡事項</h3>
          </div>
          {#if items.length}
            <ol class="pres-item-list">
              {#each items as item, idx}
                <li>
                  <span class="pres-num">{idx + 1}</span>
                  <span class="pres-text">{item}</span>
                </li>
              {/each}
            </ol>
          {:else}
            <p class="empty-copy">此日尚無聯絡事項</p>
          {/if}
        </section>

        {#if nextDayReview}
          <aside class="card pres-review-card" aria-label="下個上課日複習考">
            <div class="pres-card-header">
              <span class="icon-badge review"><Bell size={22} /></span>
              <h3>下個上課日複習考</h3>
            </div>
            <p class="pres-review-text">{nextDayReview}</p>
          </aside>
        {/if}
      </div>
    {/if}
  {:else}
    <!-- Workspace Edit / Historical Read Mode -->
    <div class="page-container">
      <div class="page-header-bar">
        <div class="page-title-group">
          <h2 class="page-title">聯絡簿</h2>
          <p class="page-subtitle">每日聯絡事項與下個上課日複習考，系統自動保留最近七個日曆天。</p>
        </div>
        <div class="header-actions">
          <HistoryNav {dates} {date} busy={!ready || $saving} onChange={changeDate} />
          <button
            type="button"
            class="btn-primary"
            disabled={!ready || !loaded || $saving}
            on:click={() => requestNavigation(() => onDisplay(date))}
          >
            <Monitor size={16} /> 白板展示
          </button>
        </div>
      </div>

      {#if error}<p class="error" role="alert">{error}</p>{/if}
      {#if rolloverDates.length}
        <button
          class="btn-outline"
          style="margin-bottom: 12px;"
          on:click={() =>
            requestNavigation(() => {
              dates = rolloverDates;
              load(dates[0]);
            })}
        >
          切換到今天
        </button>
      {/if}

      {#if !ready}
        <div class="empty-state">載入中…</div>
      {:else if !loaded}
        <div class="empty-state">
          此日期沒有可顯示的聯絡簿。
          <button class="btn-outline" on:click={() => load(date)}>重新載入</button>
        </div>
      {:else if historical}
        <div class="historical-banner">
          <span class="badge badge-muted">歷史快照・唯讀</span>
          <span class="description">歷史日期的聯絡簿僅供檢視或投放到白板回顧。</span>
        </div>
        <div class="pres-contact-grid workspace-reading" class:has-review={Boolean(nextDayReview)}>
          <section class="card">
            <div class="card-heading">
              <span class="icon-badge accent"><NotebookPen size={18} /></span>
              <h3>聯絡事項</h3>
            </div>
            {#if items.length}
              <ol class="reading-list">
                {#each items as item, idx}
                  <li>
                    <span class="reading-num">{idx + 1}</span>
                    <span class="reading-text">{item}</span>
                  </li>
                {/each}
              </ol>
            {:else}
              <p class="description">此日尚無聯絡事項</p>
            {/if}
          </section>
          {#if nextDayReview}
            <aside class="card review-readonly-card">
              <div class="card-heading">
                <span class="icon-badge review"><Bell size={18} /></span>
                <h3>下個上課日複習考</h3>
              </div>
              <p class="review-readonly-text">{nextDayReview}</p>
            </aside>
          {/if}
        </div>
      {:else}
        {#key date}
          <form
            class="editor-form"
            use:draftGuard={{ value: draft, ready, save }}
            on:submit|preventDefault={() => {
              save().catch(() => {});
            }}
          >
            <div class="editor-grid">
              <section class="card review-editor">
                <div class="card-heading">
                  <span class="icon-badge review"><Bell size={18} /></span>
                  <label for="next-day-review" class="heading-label">下個上課日複習考</label>
                </div>
                <p class="description field-help" id="next-day-review-help">
                  今天抄在聯絡簿，下個上課日會自動顯示在首頁「今日複習考」（自動跳過週末與假日）。沒有複習考可留白。
                </p>
                <textarea
                  id="next-day-review"
                  rows="4"
                  bind:value={nextDayReview}
                  aria-describedby="next-day-review-help"
                  placeholder="例如：數學第四單元複習考（請帶量角器與直尺）"
                ></textarea>
              </section>

              <section class="card items-editor">
                <div class="card-heading">
                  <span class="icon-badge accent"><NotebookPen size={18} /></span>
                  <h3>聯絡事項</h3>
                  <button
                    type="button"
                    class="btn-outline btn-sm add-item-btn"
                    on:click={() => (items = [...items, ''])}
                  >
                    <Plus size={15} /> 新增事項
                  </button>
                </div>

                {#if !items.length}
                  <div class="empty-items">
                    <p class="description">今天尚未新增事項，點擊上方「新增事項」開始編寫。</p>
                  </div>
                {/if}

                <div class="item-list">
                  {#each items as item, i}
                    <div class="item-editor">
                      <label class="item-num-badge" for={'contact-item-' + i}>{i + 1}</label>
                      <textarea
                        id={'contact-item-' + i}
                        aria-label={'聯絡事項 ' + (i + 1)}
                        rows="2"
                        bind:value={items[i]}
                        placeholder="輸入作業、攜帶物品或提醒事項"
                      ></textarea>
                      <div class="item-actions">
                        <button
                          type="button"
                          class="btn-outline btn-icon"
                          aria-label="上移"
                          title="上移"
                          disabled={i === 0}
                          on:click={() => move(i, -1)}
                        >
                          <ArrowUp size={15} />
                        </button>
                        <button
                          type="button"
                          class="btn-outline btn-icon"
                          aria-label="下移"
                          title="下移"
                          disabled={i === items.length - 1}
                          on:click={() => move(i, 1)}
                        >
                          <ArrowDown size={15} />
                        </button>
                        <button
                          type="button"
                          class="btn-outline btn-icon del-btn"
                          aria-label={'刪除事項 ' + (i + 1)}
                          title="刪除"
                          on:click={() => (items = items.filter((_, index) => index !== i))}
                        >
                          <Trash2 size={15} />
                        </button>
                      </div>
                    </div>
                  {/each}
                </div>
              </section>
            </div>

            <div class="save-bar card">
              <span class="save-status" class:is-dirty={$dirty}>
                {$dirty ? '有尚未儲存的修改' : '所有內容皆已儲存'}
              </span>
              <button
                class="btn-primary"
                type="submit"
                disabled={$saving || !$dirty || rolloverDates.length > 0}
              >
                <Save size={16} /> 儲存聯絡簿
              </button>
            </div>
          </form>
        {/key}
      {/if}
    </div>
  {/if}
</div>

<style>
  .contact-page {
    overflow-y: auto;
  }
  .contact-page.presentation {
    display: flex;
    flex-direction: column;
    gap: clamp(10px, 1.4dvh, 18px);
    height: 100%;
    min-height: 0;
    overflow: hidden;
    padding: 0;
  }

  .error {
    color: var(--danger);
    background: var(--danger-bg);
    border: 1px solid var(--danger-border);
    padding: 10px 14px;
    border-radius: var(--radius);
    margin-bottom: 12px;
    font-weight: 600;
  }

  .description {
    color: var(--text-secondary);
    font-size: calc(var(--ui-font, 14px) * 13.5 / 14);
  }

  /* ==================== PRESENTATION MODE ==================== */
  .pres-context-strip {
    flex-shrink: 0;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 10px 16px;
    padding: 0 4px;
  }
  .pres-date-group {
    display: flex;
    align-items: center;
    gap: 12px;
  }
  .pres-date-text {
    font-size: clamp(1.15rem, 0.85rem + min(0.9dvw, 1.2dvh), 1.95rem);
    font-weight: 800;
    color: var(--text-primary);
    font-variant-numeric: tabular-nums;
  }

  .pres-contact-grid {
    flex: 1;
    min-height: 0;
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: clamp(16px, 2dvw, 32px);
    align-items: stretch;
  }

  /* When NO review card, center contact items with comfortable ultra-wide reading measure */
  .presentation .pres-contact-grid:not(.has-review) {
    justify-items: center;
  }
  .presentation .pres-contact-grid:not(.has-review) .pres-items-card {
    width: min(100%, 44ch);
    max-width: 100%;
  }

  @container workspace (min-width: 1020px) {
    .pres-contact-grid.has-review {
      grid-template-columns: minmax(0, 1.45fr) minmax(300px, 0.85fr);
    }
  }

  .pres-items-card,
  .pres-review-card {
    display: flex;
    flex-direction: column;
    min-height: 0;
    padding: clamp(20px, 2.6dvh, 36px) clamp(22px, 2.4dvw, 40px);
    border-radius: var(--radius-xl);
    overflow-y: auto;
    container: contact-card / inline-size;
  }
  .pres-review-card {
    background: var(--review-bg);
    border-color: var(--review-border);
  }
  .pres-card-header {
    display: flex;
    align-items: center;
    gap: 14px;
    padding-bottom: clamp(12px, 1.4dvh, 20px);
    margin-bottom: clamp(12px, 1.4dvh, 20px);
    border-bottom: 2px solid var(--border);
    flex-shrink: 0;
  }
  .pres-review-card .pres-card-header {
    border-bottom-color: var(--review-border);
  }
  .pres-card-header h3 {
    font-size: clamp(1.3rem, 0.9rem + min(1.2dvw, 1.8dvh), 2.4rem);
    font-weight: 800;
  }

  .pres-item-list {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: clamp(10px, 1.6dvh, 22px);
  }
  .pres-item-list li {
    display: flex;
    align-items: flex-start;
    gap: clamp(14px, 1.4dvw, 24px);
    padding-bottom: clamp(10px, 1.4dvh, 18px);
    border-bottom: 1px dashed var(--border);
  }
  .pres-item-list li:last-child {
    border-bottom: none;
  }
  .pres-num {
    flex-shrink: 0;
    width: 1.7em;
    height: 1.7em;
    border-radius: 50%;
    background: var(--accent);
    color: #ffffff;
    font-size: clamp(1.25rem, 0.9rem + min(1.2dvw, 1.8dvh), 2.5rem);
    font-weight: 800;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    margin-top: 0.08em;
    font-variant-numeric: tabular-nums;
  }
  .pres-text {
    font-size: clamp(1.6rem, 1rem + min(1.8dvw, 2.8dvh), 3.8rem);
    font-weight: 700;
    line-height: 1.5;
    color: var(--text-primary);
    white-space: pre-wrap;
    overflow-wrap: anywhere;
  }
  .pres-review-text {
    font-size: clamp(1.5rem, 0.95rem + min(1.5dvw, 2.4dvh), 3.2rem);
    font-weight: 800;
    line-height: 1.55;
    color: #7c2d12;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
  }
  .empty-copy {
    color: var(--text-secondary);
    font-size: clamp(1.1rem, 0.9rem + 0.6dvw, 1.6rem);
  }

  /* ==================== WORKSPACE EDIT MODE ==================== */
  .header-actions {
    display: flex;
    align-items: center;
    gap: 12px;
    flex-wrap: wrap;
  }
  .historical-banner {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 16px;
  }
  .workspace-reading {
    flex: none;
  }
  .reading-list {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  .reading-list li {
    display: flex;
    align-items: flex-start;
    gap: 12px;
    padding: 8px 0;
    border-bottom: 1px dashed var(--border);
  }
  .reading-list li:last-child { border-bottom: none; }
  .reading-num {
    width: 26px;
    height: 26px;
    border-radius: 50%;
    background: var(--accent-soft);
    color: var(--accent);
    font-weight: 800;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }
  .reading-text {
    font-size: calc(var(--ui-font, 14px) * 16 / 14);
    line-height: 1.6;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
  }
  .review-readonly-card {
    background: var(--review-bg);
    border-color: var(--review-border);
  }
  .review-readonly-text {
    font-size: calc(var(--ui-font, 14px) * 16 / 14);
    font-weight: 700;
    color: #7c2d12;
    line-height: 1.6;
    white-space: pre-wrap;
  }

  .editor-form {
    display: flex;
    flex-direction: column;
    gap: 18px;
  }
  .editor-grid {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: 18px;
    align-items: start;
  }
  @container workspace (min-width: 1020px) {
    .editor-grid {
      grid-template-columns: minmax(280px, 0.85fr) minmax(0, 1.4fr);
    }
  }

  .card-heading {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 12px;
  }
  .card-heading h3,
  .heading-label {
    font-size: calc(var(--ui-font, 14px) * 16 / 14);
    font-weight: 700;
    color: var(--text-primary);
  }
  .add-item-btn {
    margin-inline-start: auto;
  }
  .field-help {
    margin-bottom: 12px;
  }
  textarea {
    display: block;
    width: 100%;
    resize: vertical;
    line-height: 1.65;
  }

  .empty-items {
    padding: 20px;
    text-align: center;
    background: var(--bg-subtle);
    border-radius: var(--radius);
    border: 1px dashed var(--border-strong);
  }

  .item-list {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  .item-editor {
    display: grid;
    grid-template-columns: 32px minmax(0, 1fr) auto;
    gap: 10px;
    align-items: start;
  }
  .item-num-badge {
    width: 30px;
    height: 30px;
    margin-top: 6px;
    border-radius: 50%;
    background: var(--accent-soft);
    color: var(--accent);
    border: 1px solid var(--accent-border);
    font-weight: 800;
    font-size: calc(var(--ui-font, 14px) * 13 / 14);
    display: inline-flex;
    align-items: center;
    justify-content: center;
  }
  .item-actions {
    display: flex;
    gap: 4px;
    margin-top: 2px;
  }
  .del-btn {
    color: var(--danger);
    border-color: var(--danger-border);
  }
  .del-btn:hover {
    background: var(--danger-bg);
  }

  .save-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 12px;
    padding: 14px 20px;
  }
  .save-status {
    font-weight: 600;
    color: var(--text-secondary);
  }
  .save-status.is-dirty {
    color: var(--review);
  }

  @container workspace (max-width: 600px) {
    .item-editor {
      grid-template-columns: 30px minmax(0, 1fr);
    }
    .item-actions {
      grid-column: 2;
    }
  }
</style>
