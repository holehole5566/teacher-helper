<script lang="ts">
  import { draftGuard, markDraftSaved } from '../../stores/draft';
  import { onMount } from 'svelte';
  import { GetSettings, SaveSettings, SelectCountdownMusics, GetCountdownMusicData, ValidateRandomPool } from '../../../../wailsjs/go/main/App';
  import { verifyAndRun } from '../../stores/auth';
  import { Square, Play, X, Volume1, Volume2, Plus, Save, Check, RefreshCw, Music } from 'lucide-svelte';

  let ready = false;
  type MusicTrack = { path: string; in_random: boolean };
  type CountdownTimeMusic = { time: string; mode: string; index: number };

  let countdownTimes: string[] = [];
  let countdownMusics: MusicTrack[] = [];
  let countdownTimeMusicMap: CountdownTimeMusic[] = [];
  let countdownVolume = 0.5;
  let audioOutputDevice = '';
  let audioDevices: { deviceId: string; label: string }[] = [];
  let testAudios: (HTMLAudioElement | null)[] = [];
  let saved = false;

  let timeMusicSettings: Record<string, { mode: string; index: number }> = {};

  async function refreshAudioDevices() {
    try {
      try {
        const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
        stream.getTracks().forEach(t => t.stop());
      } catch {}
      const devices = await navigator.mediaDevices.enumerateDevices();
      audioDevices = devices
        .filter(d => d.kind === 'audiooutput' && !d.label.startsWith('通訊') && !d.label.startsWith('預設'))
        .map(d => ({ deviceId: d.deviceId, label: d.label || `未知裝置 (${d.deviceId.slice(0, 8)})` }));
    } catch {
      audioDevices = [];
    }
  }

  async function loadSettings() {
    const s = await GetSettings();
    countdownTimes = (s.countdown_times || []).slice().sort();
    countdownMusics = (s.countdown_musics || []).map((t: any) => ({ path: t.path, in_random: t.in_random }));
    countdownTimeMusicMap = (s.countdown_time_music_map || []).map((m: any) => ({ time: m.time, mode: m.mode || 'random', index: m.index || 0 }));
    countdownVolume = s.countdown_volume > 0 ? s.countdown_volume : 0.5;
    audioOutputDevice = s.audio_output_device || '';
    await refreshAudioDevices();
    testAudios = countdownMusics.map(() => null);
    rebuildTimeMusicSettings();
  }

  function rebuildTimeMusicSettings() {
    const map: Record<string, { mode: string; index: number }> = {};
    for (const t of countdownTimes) {
      const entry = countdownTimeMusicMap.find(m => m.time === t);
      map[t] = entry ? { mode: entry.mode, index: entry.index } : { mode: 'random', index: 0 };
    }
    timeMusicSettings = map;
  }

  function syncMapFromSettings() {
    countdownTimeMusicMap = Object.entries(timeMusicSettings).map(([time, v]) => ({
      time, mode: v.mode, index: v.index
    }));
  }

  function onTimeMusicModeChange(t: string, e: Event) {
    timeMusicSettings[t] = { ...timeMusicSettings[t], mode: (e.target as HTMLSelectElement).value };
    timeMusicSettings = { ...timeMusicSettings };
    syncMapFromSettings();
  }

  function onTimeMusicIndexChange(t: string, e: Event) {
    timeMusicSettings[t] = { ...timeMusicSettings[t], index: Number((e.target as HTMLSelectElement).value) };
    timeMusicSettings = { ...timeMusicSettings };
    syncMapFromSettings();
  }

  async function addMusics() {
    const paths = await SelectCountdownMusics();
    if (!paths || paths.length === 0) return;
    const existing = new Set(countdownMusics.map(t => t.path));
    const newTracks: MusicTrack[] = paths
      .filter(p => !existing.has(p))
      .map(p => ({ path: p, in_random: true }));
    countdownMusics = [...countdownMusics, ...newTracks];
    testAudios = countdownMusics.map(() => null);
  }

  function removeTrack(i: number) {
    stopTrackAudio(i);
    countdownMusics = countdownMusics.filter((_, idx) => idx !== i);
    testAudios = countdownMusics.map(() => null);
    countdownTimeMusicMap = countdownTimeMusicMap.map(m => ({
      ...m,
      index: m.index > i ? m.index - 1 : m.index === i ? 0 : m.index
    }));
    rebuildTimeMusicSettings();
  }

  function stopTrackAudio(i: number) {
    if (testAudios[i]) { testAudios[i]!.pause(); testAudios[i] = null; testAudios = [...testAudios]; }
  }

  async function previewTrack(i: number) {
    if (testAudios[i]) { stopTrackAudio(i); return; }
    try {
      const url = await GetCountdownMusicData(i);
      if (!url) return;
      const a = new Audio(url);
      a.volume = countdownVolume;
      const deviceId = audioOutputDevice || 'default';
      try { await (a as any).setSinkId(deviceId); } catch {}
      a.onended = () => { testAudios[i] = null; testAudios = [...testAudios]; };
      testAudios[i] = a;
      testAudios = [...testAudios];
      a.play().catch(() => {});
    } catch (e: any) {
      alert('無法播放：' + (e?.message || '檔案可能已被移動或刪除'));
    }
  }

  async function handleSave() {
    const hasRandomMode = countdownMusics.length > 0 && (
      countdownTimes.some(t => {
        const entry = countdownTimeMusicMap.find(m => m.time === t);
        return !entry || entry.mode === 'random';
      })
    );
    if (hasRandomMode) {
      const valid = await ValidateRandomPool();
      if (!valid) {
        alert('請至少將一首音樂加入隨機清單');
        return;
      }
    }

    try {
      await verifyAndRun(async () => {
        const current = await GetSettings();
        await SaveSettings(Object.assign(current, {
          countdown_volume: countdownVolume,
          countdown_musics: countdownMusics,
          countdown_time_music_map: countdownTimeMusicMap,
          audio_output_device: audioOutputDevice,
        }));
      }, '儲存音樂設定');
      markDraftSaved();
      saved = true;
      setTimeout(() => { saved = false; }, 2200);
    } catch (e: any) {
      if (e.message !== '驗證失敗或已取消') {
        alert('儲存失敗: ' + e.message);
      }
    }
  }

  onMount(() => {
    loadSettings()
      .then(() => { ready = true; })
      .catch((e) => alert('載入失敗，請重新開啟此頁：' + e));
  });
</script>

<div class="settings-section" use:draftGuard={{ value: JSON.stringify([countdownMusics, countdownTimeMusicMap, countdownVolume, audioOutputDevice]), ready, save: handleSave }}>
  <div class="section-head">
    <h3 class="section-title">倒數音樂管理</h3>
    <p class="section-desc">選擇上課倒數時播放的 MP3 音樂、音量與輸出裝置</p>
  </div>

  <div class="form-group">
    <div class="label-row">
      <span class="field-label">音樂清單</span>
      <button class="btn-secondary btn-sm" on:click={addMusics}>
        <Plus size={14} />
        新增音樂檔案
      </button>
    </div>

    {#if countdownMusics.length > 0}
      <div class="music-list">
        {#each countdownMusics as track, i}
          <div class="music-row">
            <span class="music-icon"><Music size={15} /></span>
            <span class="music-name">{track.path.split(/[/\\]/).pop()}</span>
            <label class="random-toggle">
              <input type="checkbox" bind:checked={countdownMusics[i].in_random} />
              加入隨機
            </label>
            <button class="btn-outline btn-sm icon-only" on:click={() => previewTrack(i)} title={testAudios[i] ? '停止試聽' : '試聽'}>
              {#if testAudios[i]}
                <Square size={12} />
              {:else}
                <Play size={12} />
              {/if}
            </button>
            <button class="btn-icon del-btn" on:click={() => removeTrack(i)} title="移除">
              <X size={14} />
            </button>
          </div>
        {/each}
      </div>

      <div class="volume-card">
        <span class="vol-label">播放音量</span>
        <span class="vol-icon"><Volume1 size={16} /></span>
        <input type="range" min="0" max="1" step="0.05" bind:value={countdownVolume} />
        <span class="vol-icon"><Volume2 size={16} /></span>
        <span class="vol-value">{Math.round(countdownVolume * 100)}%</span>
      </div>
    {:else}
      <div class="empty-box">尚未加入任何音樂檔案，點擊右上角新增</div>
    {/if}
  </div>

  {#if countdownTimes.length > 0 && countdownMusics.length > 0}
    <div class="form-group">
      <span class="field-label">各時段音樂配對</span>
      <div class="time-music-list">
        {#each countdownTimes as t}
          {#if timeMusicSettings[t]}
            <div class="time-music-row">
              <span class="tm-time">{t}</span>
              <select
                class="tm-select"
                value={timeMusicSettings[t].mode}
                on:change={e => onTimeMusicModeChange(t, e)}
              >
                <option value="random">隨機播放</option>
                <option value="index">指定曲目</option>
                <option value="none">靜音不播放</option>
              </select>
              {#if timeMusicSettings[t].mode === 'index'}
                <select
                  class="tm-select tm-track"
                  value={timeMusicSettings[t].index}
                  on:change={e => onTimeMusicIndexChange(t, e)}
                >
                  {#each countdownMusics as track, i}
                    <option value={i}>{track.path.split(/[/\\]/).pop()}</option>
                  {/each}
                </select>
              {/if}
            </div>
          {/if}
        {/each}
      </div>
    </div>
  {/if}

  <div class="form-group">
    <label for="audio-device">音訊輸出裝置</label>
    <div class="inline-form">
      <select id="audio-device" bind:value={audioOutputDevice} style="flex:1">
        <option value="">跟隨系統預設</option>
        {#each audioDevices as device}
          <option value={device.deviceId}>{device.label}</option>
        {/each}
      </select>
      <button class="btn-outline btn-sm" on:click={refreshAudioDevices}>
        <RefreshCw size={13} />
        重新偵測
      </button>
    </div>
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

  .label-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 10px;
  }

  .field-label {
    font-size: 13px;
    font-weight: 600;
    color: var(--text-primary);
  }

  .music-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  .music-row {
    display: flex;
    align-items: center;
    gap: 10px;
    background: var(--bg-subtle);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 8px 12px;
  }

  .music-icon {
    color: var(--accent);
    display: inline-flex;
  }

  .music-name {
    flex: 1;
    font-size: 13px;
    font-weight: 500;
    color: var(--text-primary);
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .random-toggle {
    display: flex;
    align-items: center;
    gap: 5px;
    font-size: 12px;
    color: var(--text-secondary);
    white-space: nowrap;
    cursor: pointer;
    margin: 0 !important;
  }

  .icon-only {
    padding: 6px 8px;
  }

  .del-btn:hover {
    background: var(--danger-soft);
    color: var(--danger);
  }

  .volume-card {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-top: 12px;
    padding: 10px 14px;
    background: var(--bg-subtle);
    border: 1px solid var(--border);
    border-radius: 10px;
  }

  .vol-label {
    font-size: 12.5px;
    font-weight: 600;
    color: var(--text-secondary);
    margin-right: 4px;
  }

  .volume-card input[type="range"] {
    flex: 1;
    max-width: 220px;
    padding: 0;
    border: none;
    box-shadow: none;
    accent-color: var(--accent);
  }

  .vol-icon {
    display: inline-flex;
    align-items: center;
    color: var(--text-secondary);
  }

  .vol-value {
    font-size: 12.5px;
    font-weight: 700;
    font-variant-numeric: tabular-nums;
    color: var(--accent);
    min-width: 38px;
    text-align: right;
  }

  .empty-box {
    background: var(--bg-subtle);
    border: 1px dashed var(--border-strong);
    border-radius: 10px;
    padding: 20px;
    text-align: center;
    font-size: 13px;
    color: var(--text-tertiary);
  }

  .time-music-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
    margin-top: 8px;
  }

  .time-music-row {
    display: flex;
    align-items: center;
    gap: 10px;
    background: var(--bg-subtle);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 8px 12px;
  }

  .tm-time {
    font-size: 13px;
    font-weight: 700;
    font-variant-numeric: tabular-nums;
    color: var(--accent);
    min-width: 50px;
  }

  .tm-select {
    font-size: 12.5px;
    padding: 6px 10px;
    cursor: pointer;
  }

  .tm-track {
    flex: 1;
    max-width: 240px;
  }

  .form-actions {
    display: flex;
    align-items: center;
    gap: 12px;
    padding-top: 4px;
  }

  .save-btn {
    padding: 9px 22px;
    font-size: 13.5px;
    font-weight: 600;
  }
</style>
