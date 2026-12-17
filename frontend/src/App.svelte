<script>
  import { onMount } from 'svelte';
  import { analyze, getHistory, deleteItem, clearHistory, getStats } from './api.js';
  import ResultCard from './lib/ResultCard.svelte';
  import StatsBar from './lib/StatsBar.svelte';

  const MAX = 2000;
  const EXAMPLES = [
    'I absolutely love this phone, the battery lasts forever!',
    'The delivery was late and the food was cold.',
    'The meeting is scheduled for 3pm on Tuesday.',
  ];

  let text = $state('');
  let result = $state(null);
  let history = $state([]);
  let stats = $state(null);
  let filter = $state('');
  let loading = $state(false);
  let error = $state('');

  async function refresh() {
    const [h, s] = await Promise.all([getHistory(filter), getStats()]);
    history = h.items;
    stats = s;
  }

  async function submit(event) {
    event.preventDefault();
    if (!text.trim()) return;
    loading = true;
    error = '';
    try {
      result = await analyze(text);
      await refresh();
    } catch (err) {
      error = err.message;
    } finally {
      loading = false;
    }
  }

  async function remove(id) {
    await deleteItem(id);
    if (result?.id === id) result = null;
    await refresh();
  }

  async function clearAll() {
    if (!confirm('Delete all saved analyses?')) return;
    await clearHistory();
    result = null;
    await refresh();
  }

  function setFilter(label) {
    filter = label;
    refresh().catch((err) => (error = err.message));
  }

  onMount(() => {
    refresh().catch(() => (error = 'Cannot reach the API. Is the Flask server running on port 5000?'));
  });
</script>

<main>
  <header>
    <h1>Sentiment Analyzer</h1>
    <p>Paste a review, a tweet or a message. A DistilBERT model reads it and says whether it is positive, negative or neutral.</p>
  </header>

  <section class="sheet">
    <form onsubmit={submit}>
      <label for="text">Text</label>
      <textarea id="text" bind:value={text} maxlength={MAX} rows="5" placeholder="Type or paste some text…"></textarea>
      <div class="row">
        <div class="examples">
          <span class="muted small">Try:</span>
          {#each EXAMPLES as example}
            <button type="button" class="link" onclick={() => (text = example)}>{example.slice(0, 30)}…</button>
          {/each}
        </div>
        <span class="count">{text.length} / {MAX}</span>
      </div>
      <button class="primary" disabled={loading || !text.trim()}>
        {loading ? 'Reading…' : 'Analyze'}
      </button>
    </form>
    {#if error}<p class="error">{error}</p>{/if}
    {#if result}<ResultCard {result} />{/if}
  </section>

  {#if stats}<StatsBar {stats} />{/if}

  <section class="history">
    <div class="row">
      <h2>History</h2>
      <div class="filters" role="group" aria-label="Filter history">
        {#each [['', 'All'], ['POSITIVE', 'Positive'], ['NEGATIVE', 'Negative'], ['NEUTRAL', 'Neutral']] as [value, label]}
          <button class="tab" class:active={filter === value} aria-pressed={filter === value} onclick={() => setFilter(value)}>{label}</button>
        {/each}
        {#if history.length}<button class="link danger" onclick={clearAll}>Clear all</button>{/if}
      </div>
    </div>
    {#if history.length === 0}
      <p class="muted">Nothing analyzed yet. Results you run above are saved here.</p>
    {:else}
      <ul>
        {#each history as item (item.id)}
          <li>
            <span class="mark {item.label.toLowerCase()}" title={item.label}></span>
            <span class="text">{item.text}</span>
            <span class="muted small">{Math.round(item.confidence * 100)}%</span>
            <button class="link" aria-label="Delete this analysis" onclick={() => remove(item.id)}>Delete</button>
          </li>
        {/each}
      </ul>
    {/if}
  </section>
</main>

<style>
  main {
    max-width: 720px;
    margin: 0 auto;
    padding: 48px 20px 72px;
  }
  header h1 {
    font-family: var(--serif);
    font-weight: 700;
    font-size: 2.6rem;
    line-height: 1.05;
    margin: 0 0 8px;
  }
  header p {
    margin: 0;
    max-width: 56ch;
  }
  header p,
  .muted {
    color: var(--muted);
  }
  .sheet {
    background: var(--paper);
    border: 1px solid var(--rule);
    padding: 24px;
    margin-top: 28px;
  }
  label {
    font-weight: 600;
    display: block;
    margin-bottom: 8px;
  }
  textarea {
    width: 100%;
    font: inherit;
    font-size: 1.05rem;
    padding: 12px 0;
    border: 0;
    border-bottom: 2px solid var(--rule);
    background: transparent;
    color: var(--ink);
    resize: vertical;
  }
  textarea:focus {
    outline: none;
    border-bottom-color: var(--ink);
  }
  .row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
    flex-wrap: wrap;
    margin: 12px 0;
  }
  .row h2 {
    margin: 0;
    font-family: var(--serif);
    font-size: 1.5rem;
  }
  .examples,
  .filters {
    display: flex;
    align-items: center;
    gap: 4px 12px;
    flex-wrap: wrap;
  }
  .link {
    border: 0;
    background: none;
    padding: 0;
    color: var(--ink);
    font-size: 0.85rem;
    text-decoration: underline;
    text-underline-offset: 3px;
    text-decoration-color: var(--rule);
  }
  .link:hover {
    text-decoration-color: var(--ink);
  }
  .link.danger {
    color: var(--negative);
  }
  .tab {
    border: 0;
    background: none;
    padding: 4px 0;
    font-size: 0.9rem;
    color: var(--muted);
    border-bottom: 2px solid transparent;
  }
  .tab.active {
    color: var(--ink);
    border-bottom-color: var(--ink);
  }
  .count,
  .small {
    font-size: 0.8rem;
    color: var(--muted);
    font-variant-numeric: tabular-nums;
  }
  .primary {
    padding: 12px 28px;
    border: 0;
    background: var(--ink);
    color: var(--paper);
    font-weight: 600;
  }
  .error {
    color: var(--negative);
  }
  .history {
    margin-top: 36px;
  }
  ul {
    list-style: none;
    padding: 0;
    margin: 0;
    border-top: 2px solid var(--ink);
  }
  li {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 12px 0;
    border-bottom: 1px solid var(--rule);
  }
  .text {
    flex: 1;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  .mark {
    width: 4px;
    align-self: stretch;
    flex: none;
  }
  .mark.positive {
    background: var(--positive);
  }
  .mark.negative {
    background: var(--negative);
  }
  .mark.neutral {
    background: var(--neutral);
  }
</style>
