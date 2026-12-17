<script>
  let { result } = $props();

  const NAMES = { POSITIVE: 'Positive', NEGATIVE: 'Negative', NEUTRAL: 'Neutral' };
  const pct = (v) => `${Math.round(v * 100)}%`;
  const topIsNeutral = $derived(result.neutral >= result.positive && result.neutral >= result.negative);
  // Needle position on the scale: 0% = fully negative, 50% = balanced, 100% = fully positive.
  const lean = $derived(50 + (result.positive - result.negative) * 50);
</script>

<div class="result {result.label.toLowerCase()}">
  <div class="headline">
    <span class="label">{NAMES[result.label]}</span>
    <span class="confidence">{pct(result.confidence)} confidence</span>
  </div>

  <div class="gauge" role="img" aria-label="Sentiment scale, needle at {Math.round(lean)} of 100">
    <div class="scale"></div>
    <div class="needle" style="left: {lean}%"></div>
  </div>
  <div class="ends"><span>Negative</span><span>Neutral</span><span>Positive</span></div>

  <dl class="split">
    <div><dt>Positive</dt><dd>{pct(result.positive)}</dd></div>
    <div><dt>Neutral</dt><dd>{pct(result.neutral)}</dd></div>
    <div><dt>Negative</dt><dd>{pct(result.negative)}</dd></div>
  </dl>

  {#if result.label === 'NEUTRAL' && !topIsNeutral}
    <p class="note">The model leaned one way, but not strongly enough to count as real sentiment, so this is reported as neutral.</p>
  {/if}
</div>

<style>
  .result {
    margin-top: 24px;
    padding-top: 20px;
    border-top: 2px solid var(--ink);
  }
  .headline {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: 12px;
    margin-bottom: 16px;
  }
  .label {
    font-family: var(--serif);
    font-weight: 700;
    font-size: 2.4rem;
    line-height: 1;
  }
  .positive .label {
    color: var(--positive);
  }
  .negative .label {
    color: var(--negative);
  }
  .neutral .label {
    color: var(--muted);
  }
  .confidence,
  .note,
  .ends {
    color: var(--muted);
    font-size: 0.85rem;
  }
  .gauge {
    position: relative;
    height: 22px;
  }
  .scale {
    position: absolute;
    inset: 7px 0;
    background: linear-gradient(90deg, var(--negative), var(--neutral) 50%, var(--positive));
  }
  .needle {
    position: absolute;
    top: 0;
    bottom: 0;
    width: 4px;
    margin-left: -2px;
    background: var(--ink);
    box-shadow: 0 0 0 2px var(--paper);
    transition: left 0.5s cubic-bezier(0.2, 0.8, 0.2, 1);
  }
  @media (prefers-reduced-motion: reduce) {
    .needle {
      transition: none;
    }
  }
  .ends {
    display: flex;
    justify-content: space-between;
    margin-top: 4px;
  }
  .split {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    margin: 18px 0 0;
    border-top: 1px solid var(--rule);
  }
  .split div {
    padding-top: 10px;
  }
  .split dt {
    color: var(--muted);
    font-size: 0.8rem;
  }
  .split dd {
    margin: 0;
    font-family: var(--serif);
    font-weight: 600;
    font-size: 1.35rem;
    font-variant-numeric: tabular-nums;
  }
  .note {
    margin: 14px 0 0;
  }
</style>
