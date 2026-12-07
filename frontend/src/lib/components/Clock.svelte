<script lang="ts">
  import { onDestroy, onMount } from 'svelte';

  export let presentation = false;

  const timeFormatter = new Intl.DateTimeFormat('zh-TW', {
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit',
    hourCycle: 'h23',
  });

  const formatNow = () => timeFormatter.format(new Date());

  let timeText = formatNow();
  let intervalId: ReturnType<typeof setInterval> | undefined;

  onMount(() => {
    timeText = formatNow();
    intervalId = setInterval(() => {
      timeText = formatNow();
    }, 1000);
  });

  onDestroy(() => {
    if (intervalId !== undefined) {
      clearInterval(intervalId);
    }
  });
</script>

<time class="clock" class:presentation datetime={timeText} aria-label={'現在時間 ' + timeText}>
  {timeText}
</time>

<style>
  .clock {
    display: inline-block;
    font-size: clamp(1.45rem, 1rem + min(1.2dvw, 2dvh), 2.5rem);
    font-weight: 800;
    line-height: 1;
    letter-spacing: 0.03em;
    font-variant-numeric: tabular-nums;
    color: var(--text-primary);
    white-space: nowrap;
    flex-shrink: 0;
  }

  .clock.presentation {
    font-size: clamp(1.9rem, 1.1rem + min(2.2dvw, 3.4dvh), 3.6rem);
    color: var(--accent);
  }
</style>
