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
    font-size: clamp(28px, min(2.8vw, 4.5vh), 46px);
    font-weight: 700;
    line-height: 1;
    letter-spacing: 0.02em;
    font-variant-numeric: tabular-nums;
    color: var(--text-primary);
    white-space: nowrap;
    flex-shrink: 0;
  }

  .clock.presentation {
    font-size: clamp(38px, min(4.8vw, 7vh), 76px);
  }
</style>
