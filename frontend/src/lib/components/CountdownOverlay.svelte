<script lang="ts">
  import { onMount, onDestroy } from 'svelte';
  import {
    GetActiveCountdownMusicData,
    GetSettings,
    GetTimetable,
    ReportError,
    DebugLog,
  } from '../../../wailsjs/go/main/App';

  export let seconds: number = 60;
  export let triggerTime: string = '';
  export let onFinished: () => void = () => {};

  const periodLabels = ['第 1 節', '第 2 節', '第 3 節', '第 4 節', '午休', '第 5 節', '第 6 節', '第 7 節'];

  let remaining = seconds;
  let audio: HTMLAudioElement | null = null;
  let upcomingClass = '';

  const interval = setInterval(() => {
    remaining--;
    if (remaining <= 0) {
      clearInterval(interval);
      stopMusic();
      onFinished();
    }
  }, 1000);

  function stopMusic() {
    if (audio) {
      audio.pause();
      audio = null;
    }
  }

  onMount(async () => {
    DebugLog(`[Countdown] onMount triggered, triggerTime=${triggerTime}, seconds=${seconds}`);
    try {
      DebugLog(`[Countdown] Calling GetActiveCountdownMusicData...`);
      const [dataUrl, settings, timetable] = await Promise.all([
        GetActiveCountdownMusicData(triggerTime),
        GetSettings(),
        GetTimetable().catch(() => null),
      ]);

      // Resolve upcoming class name if triggerTime matches a period start time
      if (triggerTime && settings?.period_times?.length && timetable) {
        const idx = settings.period_times.findIndex((t: string) => t === triggerTime);
        const dow = new Date().getDay();
        if (idx >= 0 && dow >= 1 && dow <= 5) {
          const subject = timetable[dow - 1]?.[idx] || (idx === 4 ? '午休' : '');
          if (subject) {
            upcomingClass = `${periodLabels[idx]}・${subject}`;
          }
        }
      }

      DebugLog(`[Countdown] GetActiveCountdownMusicData returned, dataUrl length=${dataUrl?.length || 0}`);
      if (dataUrl) {
        audio = new Audio(dataUrl);
        const vol = settings.countdown_volume > 0 ? settings.countdown_volume : 0.5;
        audio.volume = vol;

        const deviceId = settings.audio_output_device || 'default';
        try {
          await (audio as any).setSinkId(deviceId);
          DebugLog(`[Countdown] setSinkId("${deviceId}") succeeded`);
        } catch (e: any) {
          DebugLog(`[Countdown] setSinkId("${deviceId}") failed: ${e?.message || e}, using default`);
        }

        const sinkId = (audio as any).sinkId ?? 'unknown';
        DebugLog(`[Countdown] Audio created, volume=${vol}, sinkId="${sinkId}"`);
        try {
          const devices = await navigator.mediaDevices.enumerateDevices();
          const outputs = devices.filter((d) => d.kind === 'audiooutput');
          DebugLog(`[Countdown] Available outputs: ${outputs.map((d) => `${d.label}(${d.deviceId.slice(0, 8)})`).join(', ')}`);
        } catch {}

        audio.addEventListener('loadedmetadata', () => {
          if (audio && audio.duration < 60) {
            audio.loop = true;
            DebugLog(`[Countdown] Audio duration=${audio.duration.toFixed(1)}s < 60s, looping enabled`);
          }
        });

        DebugLog(`[Countdown] Attempting play...`);
        audio
          .play()
          .then(() => {
            DebugLog(`[Countdown] Audio play() succeeded, sinkId="${(audio as any)?.sinkId ?? 'unknown'}"`);
          })
          .catch((e: any) => {
            DebugLog(`[Countdown] Audio play() FAILED: ${e?.message || e}`);
            ReportError(`音樂播放失敗（triggerTime=${triggerTime}）：${e?.message || e}`);
          });
      } else {
        DebugLog(`[Countdown] dataUrl is empty, no music to play`);
      }
    } catch (e: any) {
      DebugLog(`[Countdown] CATCH error: ${e?.message || e}`);
      ReportError(`倒數音樂載入失敗（triggerTime=${triggerTime}）：${e?.message || e}`);
    }
  });

  onDestroy(() => {
    clearInterval(interval);
    stopMusic();
  });

  $: minutes = Math.floor(remaining / 60);
  $: secs = remaining % 60;
  $: display = minutes > 0 ? `${minutes}:${String(secs).padStart(2, '0')}` : `${secs}`;
  $: progress = remaining / seconds;
  $: urgency = remaining <= 5 ? 'critical' : remaining <= 10 ? 'warning' : 'normal';
</script>

<div class="overlay" data-urgency={urgency}>
  <div class="countdown-stage">
    <div class="ring-wrapper">
      <svg viewBox="0 0 200 200" class="ring" aria-hidden="true">
        <circle cx="100" cy="100" r="88" class="ring-bg" />
        <circle
          cx="100"
          cy="100"
          r="88"
          class="ring-progress"
          style="stroke-dashoffset: {552.92 * (1 - progress)}"
        />
      </svg>
      <span class="time" aria-live="off">{display}</span>
    </div>

    <div class="countdown-copy">
      {#if upcomingClass}
        <p class="upcoming-badge">即將開始：{upcomingClass}</p>
      {:else if triggerTime}
        <p class="upcoming-badge">{triggerTime} 預備鐘</p>
      {/if}
      <p class="label">上課倒數</p>
      <p class="sublabel">請盡快回到座位，準備好課本與文具</p>
    </div>
  </div>
</div>

<style>
  .overlay {
    position: fixed;
    inset: 0;
    z-index: 99999;
    background: radial-gradient(circle at 50% 45%, #23333d 0%, #131b21 75%);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: clamp(20px, 4dvh, 48px) clamp(24px, 5dvw, 64px);
    user-select: none;
    cursor: default;
  }

  .countdown-stage {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: clamp(24px, 4dvh, 48px);
    text-align: center;
    color: #ffffff;
  }

  /* Horizontal heroic layout on ultra-wide whiteboards */
  @media (min-width: 1100px) and (min-aspect-ratio: 16/10) {
    .countdown-stage {
      flex-direction: row;
      gap: clamp(48px, 6dvw, 110px);
      text-align: left;
    }
  }

  .ring-wrapper {
    position: relative;
    width: clamp(240px, 46vmin, 480px);
    height: clamp(240px, 46vmin, 480px);
    flex-shrink: 0;
  }

  .ring {
    width: 100%;
    height: 100%;
    transform: rotate(-90deg);
  }

  .ring-bg {
    fill: none;
    stroke: rgba(255, 255, 255, 0.12);
    stroke-width: 10;
  }

  .ring-progress {
    fill: none;
    stroke: #38bdf8;
    stroke-width: 10;
    stroke-linecap: round;
    stroke-dasharray: 552.92;
    transition: stroke-dashoffset 1s linear, stroke 0.35s ease;
  }
  .overlay[data-urgency='warning'] .ring-progress {
    stroke: #f59e0b;
  }
  .overlay[data-urgency='critical'] .ring-progress {
    stroke: #f87171;
  }

  .time {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: clamp(4.5rem, 16vmin, 10rem);
    font-weight: 800;
    font-variant-numeric: tabular-nums;
    letter-spacing: -0.03em;
  }

  .countdown-copy {
    display: flex;
    flex-direction: column;
    gap: clamp(10px, 1.5dvh, 20px);
  }

  .upcoming-badge {
    display: inline-flex;
    align-self: center;
    padding: clamp(6px, 0.9dvh, 12px) clamp(16px, 1.8dvw, 28px);
    border-radius: 999px;
    background: rgba(56, 189, 248, 0.18);
    border: 1px solid rgba(56, 189, 248, 0.45);
    color: #bae6fd;
    font-size: clamp(1.1rem, 2.6vmin, 2.2rem);
    font-weight: 700;
  }
  @media (min-width: 1100px) and (min-aspect-ratio: 16/10) {
    .upcoming-badge {
      align-self: flex-start;
    }
  }

  .label {
    font-size: clamp(2rem, 5vmin, 4.2rem);
    font-weight: 800;
    line-height: 1.15;
    letter-spacing: 0.04em;
  }

  .sublabel {
    font-size: clamp(1.1rem, 2.4vmin, 2rem);
    color: rgba(255, 255, 255, 0.78);
    font-weight: 500;
  }
</style>
