<script>
  import { onMount } from 'svelte';
  import { json, scaleLinear, scaleBand, max, format } from 'd3';
  let cities=$state([]), countries=$state([]), audit=$state(null), error=$state('');
  let first=$state('Japan|Tokyo'), second=$state('United States|Chicago');
  let revealed=$state(false), order=$state('gap'), selectedCountry=$state('Canada');
  let tooltip=$state(null);
  const colours=['#ad4d32','#087b78'];
  const f1=format('.1f'), f2=format('.2f');
  const source='https://github.com/yiboooooooo/numbeo-scraper/blob/main/data/kaggle_cost_of_living_2022.csv';
  let valid=$derived(cities.filter(d=>d.rent_burden!==null&&d.purchase_multiple!==null).sort((a,b)=>a.city.localeCompare(b.city)||a.country.localeCompare(b.country)));
  let pair=$derived([cities.find(d=>d.id===first),cities.find(d=>d.id===second)].filter(Boolean));
  let rentScale=$derived(scaleLinear().domain([0,Math.max(50,max(pair,d=>d.rent_burden)||50)]).nice().range([140,580]));
  let buyScale=$derived(scaleLinear().domain([0,Math.max(25,max(pair,d=>d.purchase_multiple)||25)]).nice().range([140,580]));
  let sorted=$derived([...countries].sort((a,b)=>order==='name'?a.country.localeCompare(b.country):order==='buy'?b.buy_spread-a.buy_spread:(b.buy_spread-b.rent_spread)-(a.buy_spread-a.rent_spread)));
  let spreadScale=$derived(scaleLinear().domain([1,Math.max(5,max(countries,d=>Math.max(d.rent_spread,d.buy_spread))||5)]).nice().range([215,720]));
  let rowScale=$derived(scaleBand().domain(sorted.map(d=>d.country)).range([65,65+sorted.length*32]).padding(.25));
  let chosen=$derived(countries.find(d=>d.country===selectedCountry));
  let example=$derived(first==='Japan|Tokyo'&&second==='United States|Chicago');
  function reset(){first='Japan|Tokyo';second='United States|Chicago';revealed=false;tooltip=null;}
  function show(event,text){tooltip={text,x:Math.max(8,Math.min(event.clientX+12,window.innerWidth-285)),y:Math.max(8,Math.min(event.clientY+14,window.innerHeight-110))};}
  onMount(async()=>{try{[cities,countries,audit]=await Promise.all(['cities','countries','audit'].map(n=>json(`${import.meta.env.BASE_URL}data/${n}.json`)));}catch(e){error='The dataset could not be loaded. Start the included local server and reload this page.';console.error(e);}});
</script>

<svelte:head><title>Two ways to call a city home · CSC316</title></svelte:head>
<a class="skip" href="#story">Skip to story</a>
<header><a href="#story" class="brand"><span class="brand-mark">⌂</span> CITY / HOME</a><nav aria-label="Page navigation"><a href="#comparison">The comparison</a><a href="#countries">The bigger picture</a><a href="#methods">Data notes</a></nav><span class="edition">2022 SNAPSHOT</span></header>
<main id="story">
  <section class="hero">
    <div class="eyebrow">A DATA STORY ABOUT HOUSING & THE CHOICE OF CITY</div>
    <h1>Two ways to<br>call a city <em>home.</em></h1>
    <div class="hero-bottom"><p>A city that works for your rental budget might tell a different story when you hope to buy. Follow two cities, then look at the bigger picture.</p><a class="round-link" href="#comparison" aria-label="Start the city comparison">↓</a></div>
    <div class="hero-rule"><span>RENT TODAY</span><span class="line"></span><span>BUY SOMEDAY?</span></div>
  </section>
  {#if error}<div class="error" role="alert">{error}</div>{:else if !audit}<p class="loading" role="status">Loading the 2022 city data…</p>{:else}
  <section class="story-section" id="comparison">
    <div class="section-intro"><span class="section-number">01 / THE COMPARISON</span><h2>Similar rent.<br>A different future?</h2><p>In Tokyo and Chicago, a city-centre one-bedroom apartment costs about 40% of the average monthly net salary. Would a home purchase look similar too?</p></div>
    <div class="city-controls"><label>First city<select bind:value={first} onchange={()=>{revealed=true;tooltip=null;}}>{#each valid as d}<option value={d.id}>{d.city}, {d.country}</option>{/each}</select></label><label>Compare with<select bind:value={second} onchange={()=>{revealed=true;tooltip=null;}}>{#each valid as d}<option value={d.id}>{d.city}, {d.country}</option>{/each}</select></label><button class="text-button" onclick={reset}>Reset to the story ↺</button></div>
    <div class="comparison-grid">
      <article class="chart-panel"><div class="panel-heading"><span class="tiny">THE MONTHLY PICTURE</span><h3>Renting</h3><p>Centre one-bedroom rent / monthly net salary</p></div>
        <svg viewBox="0 0 650 260" role="img" aria-label="Rent burden comparison, percentage of average monthly net salary">
          {#each rentScale.ticks(5) as tick}<line x1={rentScale(tick)} x2={rentScale(tick)} y1="35" y2="182" class="grid"/><text x={rentScale(tick)} y="208" text-anchor="middle" class="tick">{tick}%</text>{/each}
          {#each pair as d,i}<g role="graphics-symbol" onpointermove={e=>show(e,`${d.city}: ${f1(d.rent_burden)}% of average monthly net salary. Rent US$${format(',.2f')(d.rent_c)}; salary US$${format(',.2f')(d.salary)}.`)} onpointerleave={()=>tooltip=null}>
            <title>{d.city}: {f1(d.rent_burden)}%</title><text x="126" y={76+i*70} text-anchor="end" class="city-label">{d.city.length>14?d.city.slice(0,12)+"…":d.city}</text><rect x={rentScale(0)} y={53+i*70} width={rentScale(d.rent_burden)-rentScale(0)} height="34" fill={colours[i]} rx="2"/><text x={rentScale(d.rent_burden)+8} y={76+i*70} class="value">{f1(d.rent_burden)}%</text>
          </g>{/each}<text x="360" y="244" text-anchor="middle" class="axis-label">Share of average monthly net salary (%)</text>
        </svg>
      </article>
      <article class:unrevealed={!revealed} class="chart-panel buy-panel"><div class="panel-heading"><span class="tiny">THE LONGER-TERM PICTURE</span><h3>Buying</h3><p>90 m² centre apartment / annual net salary</p></div>
        {#if revealed}<svg viewBox="0 0 650 260" role="img" aria-label="Purchase price comparison, multiples of average annual net salary">
          {#each buyScale.ticks(5) as tick}<line x1={buyScale(tick)} x2={buyScale(tick)} y1="35" y2="182" class="grid"/><text x={buyScale(tick)} y="208" text-anchor="middle" class="tick">{tick}×</text>{/each}
          {#each pair as d,i}<g role="graphics-symbol" onpointermove={e=>show(e,`${d.city}: ${f2(d.purchase_multiple)} times average annual net salary. 90 m² × US$${format(',.2f')(d.price_m2_c)}/m². This is not years needed to save.`)} onpointerleave={()=>tooltip=null}>
            <title>{d.city}: {f2(d.purchase_multiple)} times annual net salary</title><text x="126" y={76+i*70} text-anchor="end" class="city-label">{d.city.length>14?d.city.slice(0,12)+"…":d.city}</text><rect x={buyScale(0)} y={53+i*70} width={buyScale(d.purchase_multiple)-buyScale(0)} height="34" fill={colours[i]} rx="2"/><text x={buyScale(d.purchase_multiple)+8} y={76+i*70} class="value">{f2(d.purchase_multiple)}×</text>
          </g>{/each}<text x="360" y="244" text-anchor="middle" class="axis-label">Purchase price / average annual net salary (×)</text>
        </svg>{:else}<div class="reveal-box"><p>Two similar rental ratios.<br>What happens when we compare buying?</p><button class="primary" onclick={()=>revealed=true}>Reveal the purchase comparison <span>↗</span></button></div>{/if}
      </article>
    </div>
    {#if revealed}<div class="insight" aria-live="polite"><span class="tiny">WHAT CHANGES?</span>{#if example}<p>Almost the same rent burden.<br><strong>{f1(pair[0].purchase_multiple/pair[1].purchase_multiple)}× the purchase multiple in Tokyo.</strong></p>{:else}<p>{pair[0]?.city}: <strong>{f2(pair[0]?.purchase_multiple||0)}×</strong> annual salary to buy.<br>{pair[1]?.city}: <strong>{f2(pair[1]?.purchase_multiple||0)}×</strong> annual salary to buy.</p>{/if}<span>These are city averages, not prices for the same property. The two panels use different units and scales.</span></div>{/if}
    <details class="data-table"><summary>Read the city values as a table</summary><div class="table-scroll"><table><thead><tr><th>City</th><th>Rent / salary</th><th>90 m² price / annual salary</th></tr></thead><tbody>{#each pair as d}<tr><th>{d.city}, {d.country}</th><td>{f1(d.rent_burden)}%</td><td>{revealed?`${f2(d.purchase_multiple)}×`:'Reveal comparison above'}</td></tr>{/each}</tbody></table></div></details>
    <p class="caption">Source: 2022 Numbeo/Kaggle snapshot. Quality flag = 1; positive rent, price/m² and salary. City selector includes {valid.length} complete cities.</p>
  </section>
  <section class="story-section country-section" id="countries">
    <div class="section-intro"><span class="section-number">02 / THE BIGGER PICTURE</span><h2>Even within a country,<br>the city matters.</h2><p>Does the Tokyo–Chicago contrast point to a broader question? Compare how widely renting and buying ratios vary across cities within the same country.</p></div>
    <div class="country-layout"><aside class="country-aside"><div class="large-stat">{audit.buy_wider_p90p10}<span> / {audit.countries_plotted}</span></div><p>countries show a wider relative spread for <strong>buying</strong> than for renting.</p><p class="muted">Based on {audit.cities_in_country_chart} matched cities. Only countries with at least 10 complete cities are included.</p><div class="definition"><h3>What does “spread” mean?</h3><p>We divide the 90th-percentile city value by the 10th-percentile value. A larger ratio means more variation between sampled cities.</p><p><strong>3×</strong> means the high-percentile value is three times the low-percentile value. It does not mean buying costs three times as much as renting.</p></div><label>Inspect a country<select bind:value={selectedCountry}>{#each [...countries].sort((a,b)=>a.country.localeCompare(b.country)) as d}<option value={d.country}>{d.country}</option>{/each}</select></label>{#if chosen}<div class="country-detail" aria-live="polite"><h3>{chosen.country}</h3><p>{chosen.n} matched cities</p><dl><div><dt>Renting spread</dt><dd>{f2(chosen.rent_spread)}×</dd></div><div><dt>Buying spread</dt><dd>{f2(chosen.buy_spread)}×</dd></div></dl></div>{/if}</aside>
      <article class="country-chart"><div class="chart-toolbar"><div class="legend"><span><i class="rent-dot"></i>Renting</span><span><i class="buy-dot"></i>Buying</span></div><label>Sort by<select bind:value={order}><option value="gap">Largest spread gap</option><option value="buy">Buying spread</option><option value="name">Country A–Z</option></select></label></div>
        <div class="chart-scroll"><svg viewBox={`0 0 850 ${sorted.length*32+125}`} role="img" aria-label="Within-country rent and buying spreads for 22 countries, measured by P90 divided by P10">
          <text x="10" y="28" class="tick">COUNTRY</text><text x="190" y="28" text-anchor="end" class="tick">CITIES</text>
          {#each spreadScale.ticks(5) as tick}<line x1={spreadScale(tick)} x2={spreadScale(tick)} y1="40" y2={sorted.length*32+70} class="grid"/><text x={spreadScale(tick)} y={sorted.length*32+95} text-anchor="middle" class="tick">{tick}×</text>{/each}
          {#each sorted as d}<g role="graphics-symbol" onpointermove={e=>show(e,`${d.country} · ${d.n} matched cities. Renting spread ${f2(d.rent_spread)}×; buying spread ${f2(d.buy_spread)}×.`)} onpointerleave={()=>tooltip=null}>
            <title>{d.country}: {d.n} cities, renting {f2(d.rent_spread)}, buying {f2(d.buy_spread)}</title>
            {#if selectedCountry===d.country}<rect x="0" y={rowScale(d.country)-4} width="844" height={rowScale.bandwidth()+8} fill="#e5efea" rx="3"/>{/if}
            <text x="10" y={rowScale(d.country)+rowScale.bandwidth()/2+5} class="country-label">{d.country}</text><text x="190" y={rowScale(d.country)+rowScale.bandwidth()/2+5} text-anchor="end" class="tick">{d.n}</text>
            <line x1={spreadScale(d.rent_spread)} x2={spreadScale(d.buy_spread)} y1={rowScale(d.country)+rowScale.bandwidth()/2} y2={rowScale(d.country)+rowScale.bandwidth()/2} stroke="#b7beb9" stroke-width="3"/>
            <circle cx={spreadScale(d.rent_spread)} cy={rowScale(d.country)+rowScale.bandwidth()/2} r="6" fill="#087b78"/><rect x={spreadScale(d.buy_spread)-5.5} y={rowScale(d.country)+rowScale.bandwidth()/2-5.5} width="11" height="11" fill="#ad4d32"/>
            <text x="840" y={rowScale(d.country)+rowScale.bandwidth()/2+5} text-anchor="end" class="tick">{f2(d.rent_spread)} / {f2(d.buy_spread)}</text>
          </g>{/each}<text x="470" y={sorted.length*32+122} text-anchor="middle" class="axis-label">Within-country relative spread · P90 / P10</text>
        </svg></div>
        <p class="caption">Right-hand values: renting / buying. Both measures use exactly the same cities within each country. Circle = renting; square = buying.</p>
      </article>
    </div>
    <details class="data-table"><summary>Read all country values as a table</summary><div class="table-scroll"><table><thead><tr><th>Country</th><th>Matched cities</th><th>Renting P90/P10</th><th>Buying P90/P10</th></tr></thead><tbody>{#each sorted as d}<tr><th>{d.country}</th><td>{d.n}</td><td>{f2(d.rent_spread)}</td><td>{f2(d.buy_spread)}</td></tr>{/each}</tbody></table></div></details>
    <p class="caption">Sensitivity check: using P75/P25 instead, buying has a wider spread in 19 of 22 countries. Coverage is uneven; these are observed cities, not a representative national sample.</p>
  </section>
  <section class="takeaway"><span class="section-number">03 / TAKE BOTH QUESTIONS WITH YOU</span><h2>A rental ranking answers<br>only part of the question.</h2><div class="questions"><p><span>01</span>How does rent compare with the income I expect to earn?</p><p><span>02</span>How does a home’s price compare with my annual income?</p></div><p class="takeaway-note">Use both questions to research your shortlisted cities. Then check current rents, purchase prices and your own expected earnings.</p></section>
  <section class="story-section future" id="next"><div class="section-intro"><span class="section-number">04 / NEXT IN THE PROTOTYPE</span><h2>Three ways to explore further.</h2><p>Design drafts for the next iteration. These views are not yet implemented; their visual encodings and planned interactions are documented in the process book.</p></div><div class="draft-grid">{#each [['draft-ranking.svg','01','Where does your city rank?','A searchable rent-to-income ranking, extending Yibo’s exploration.'],['draft-location.svg','02','Does moving outward help?','Compare centre and outside-centre rent burdens on one scale.'],['draft-peers.svg','03 · NOVEL VIEW','Similar rent, divergent futures','An aligned peer comparison that reveals buying differences among cities with similar rent burdens.']] as [file,n,title,desc]}<article><span class="tiny">DESIGN {n}</span><img src={`${import.meta.env.BASE_URL}drafts/${file}`} alt={`${title} — schematic design draft; illustrative values, not findings`} loading="lazy"><h3>{title}</h3><p>{desc}</p><span class="draft-label">DESIGN ONLY</span></article>{/each}</div></section>
  <section class="methods" id="methods"><div><span class="section-number">READ THE DATA CAREFULLY</span><h2>One snapshot.<br>Explicit assumptions.</h2><a href={source} target="_blank" rel="noreferrer">View the source dataset ↗</a><br><a href={`${import.meta.env.BASE_URL}data/cities.csv`} download>Download the cleaned city data ↓</a></div><div><details open><summary>How are the measures calculated?</summary><p>Rent burden = centre one-bedroom monthly rent ÷ average monthly net salary × 100. Purchase multiple = (centre price per m² × 90 m²) ÷ (average monthly net salary × 12).</p><p>Income refers to an individual average net salary. Purchase multiples are not mortgage payments or years needed to save. Rental and purchase prices are not matched properties.</p></details><details><summary>Which observations are included?</summary><p>{audit.raw_rows.toLocaleString()} original city rows; {audit.quality_rows} have data_quality = 1. Of these, {audit.rent_buy_complete} have positive complete centre rent, centre purchase price and salary. The country chart uses {audit.cities_in_country_chart} cities across {audit.countries_plotted} countries with at least 10 matched cities. Missing values are not imputed; valid extremes are retained.</p></details><details><summary>What does this story leave out?</summary><p>This is a historical 2022 Numbeo/Kaggle snapshot, not current market advice. City averages hide household differences. Crowdsourced coverage is uneven, and the quality flag does not remove all uncertainty. Taxes, financing, down payments, commuting, property size differences and household composition are outside this comparison. The country pattern describes variation, not causation.</p></details></div></section>
  {/if}
</main>
<footer><span>CITY / HOME</span><p>CSC316 · Milestone 7 · Prototype 1<br>Buying a Home Across Global Cities</p><a href="#story">Back to top ↑</a></footer>
{#if tooltip}<div class="tooltip" style:left={`${tooltip.x}px`} style:top={`${tooltip.y}px`}>{tooltip.text}</div>{/if}
