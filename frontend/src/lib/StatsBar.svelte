<script>
  let { stats } = $props();

  const LABELS = [
    ['NEGATIVE', 'Negative', 'var(--negative)'],
    ['NEUTRAL', 'Neutral', 'var(--neutral)'],
    ['POSITIVE', 'Positive', 'var(--positive)'],
  ];
</script>

<section class="stats">
  <p class="total"><strong>{stats.total}</strong> texts analyzed so far</p>
  {#if stats.total}
    <div class="stack" role="img" aria-label="Share of each sentiment label">
      {#each LABELS as [key, , color]}
        {#if stats.counts[key]}
          <div style="flex: {stats.counts[key]}; background: {color}"></div>
        {/if}
      {/each}
    </div>
  {/if}
  <div class="legend">
    {#each LABELS as [key, name, color]}
      <span><i style="background: {color}"></i>{name} {stats.counts[key]}</span>
    {/each}
  </div>
</section>

<style>
  .stats {
    margin-top: 28px;
  }
  .total {
    margin: 0 0 8px;
    color: var(--muted);
  }
  .total strong {
    font-family: var(--serif);
    font-size: 1.5rem;
    color: var(--ink);
    margin-right: 4px;
  }
  .stack {
    display: flex;
    gap: 2px;
    height: 8px;
    margin-bottom: 8px;
  }
  .legend {
    display: flex;
    gap: 18px;
    flex-wrap: wrap;
    color: var(--muted);
    font-size: 0.85rem;
  }
  .legend i {
    display: inline-block;
    width: 10px;
    height: 10px;
    margin-right: 6px;
    vertical-align: -1px;
  }
</style>
