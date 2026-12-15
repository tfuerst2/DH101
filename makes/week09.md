# Week 9 – Bots & Generators

## The Artifact

<section class="weather-bot" aria-label="Interactive fictional weather generator">
  <style>
    .weather-bot { background:#14243b; color:#fff; padding:24px; border-radius:14px; margin:20px 0; }
    .weather-bot h2,.weather-bot h3 {color:#fff;}
    .weather-bot button {background:#c4e1ff;color:#102039;border:0;border-radius:8px;padding:12px 18px;margin:6px 6px 6px 0;font:inherit;cursor:pointer;}
    .weather-bot button:focus-visible,.weather-bot summary:focus-visible {outline:3px solid #ffd166;outline-offset:4px;}
    .weather-bot summary {cursor:pointer;margin-top:16px;}
    .weather-bot li {margin:10px 0;}
    #weather-output {background:#233b58;padding:18px;border-radius:8px;line-height:1.6;}
  </style>
  <h2>Chaotic Weather Bot</h2>
  <p>Creative simulation — not a real weather forecast.</p>
  <p id="weather-output" aria-live="polite">Breaking forecast: through the Midwest heavy rain expected after sunset, with a flock of birds flying in reverse. Good luck to everyone involved.</p>
  <button type="button" id="weather-new">Generate New Forecast</button>
  <button type="button" id="weather-original">Random Original Forecast</button>
  <details>
    <summary>View all 60 original Tracery forecasts</summary>
    <ol id="weather-archive">
      <li>Breaking forecast: through the Midwest heavy rain expected after sunset, with a flock of birds flying in reverse. Good luck to everyone involved.</li>
      <li>Today&#x27;s forecast: over the Atlantic coast dramatic thunderstorms mixed with scattered confusion, with a mysterious smell of pancakes. Enjoy the sunshine while it lasts, if it lasts.</li>
      <li>Today&#x27;s forecast: over the Atlantic coast a cold front with attitude accompanied by unexpected snow, with several confused pigeons. Enjoy the sunshine while it lasts, if it lasts.</li>
      <li>Attention residents: across the desert sideways rain mixed with an overwhelming sense of regret, with the sudden appearance of tiny umbrellas. Meteorologists recommend snacks and a backup plan.</li>
      <li>Breaking forecast: in a small town outside Cleveland unexpected snow mixed with a strange feeling of déjà vu, with a mysterious smell of pancakes. Stay alert and keep a safe distance from suspicious clouds.</li>
      <li>Today&#x27;s forecast: in downtown New York a suspicious heat wave expected after sunset, with the sudden appearance of tiny umbrellas. Travel carefully, and do not challenge the wind.</li>
      <li>Meteorologists report: along the Great Lakes patches of fog expected after sunset, with unusually dramatic geese. Stay alert and keep a safe distance from suspicious clouds.</li>
      <li>The weather service warns: through central Illinois dramatic thunderstorms expected after sunset, with a mysterious smell of pancakes. Residents should stay indoors and avoid making important decisions.</li>
      <li>Meteorologists report: in Ohio mysterious hail and freezing temperatures, with a possible shower of rubber ducks. Meteorologists recommend snacks and a backup plan.</li>
      <li>Attention residents: in a small town outside Cleveland aggressive sunshine expected after sunset, with unusually dramatic geese. Residents should stay indoors and avoid making important decisions.</li>
      <li>Breaking forecast: in a small town outside Cleveland sideways rain and a sharp drop in temperature, with unconfirmed sightings of flying furniture. Enjoy the sunshine while it lasts, if it lasts.</li>
      <li>Attention residents: across Chicago a strange feeling of déjà vu beneath clouds shaped like question marks, with a mysterious smell of pancakes. Keep an umbrella nearby and trust absolutely no clouds.</li>
      <li>The weather service warns: through the Midwest heavy rain mixed with scattered confusion, with a mysterious smell of pancakes. Good luck to everyone involved.</li>
      <li>Breaking forecast: in downtown New York heavy rain and temperatures that feel personally insulting, with several confused pigeons. Stay alert and keep a safe distance from suspicious clouds.</li>
      <li>Today&#x27;s forecast: along the Great Lakes patches of fog mixed with scattered confusion, with a possible shower of rubber ducks. Good luck to everyone involved.</li>
      <li>Meteorologists report: in a small town outside Cleveland heavy rain expected after sunset, with a flock of birds flying in reverse. Keep an umbrella nearby and trust absolutely no clouds.</li>
      <li>The weather service warns: across the desert patches of fog and temperatures that feel personally insulting, with several confused pigeons. Keep an umbrella nearby and trust absolutely no clouds.</li>
      <li>Meteorologists report: in the mountains freezing temperatures accompanied by heavy rain, with the sudden appearance of tiny umbrellas. Enjoy the sunshine while it lasts, if it lasts.</li>
      <li>Today&#x27;s forecast: along the Great Lakes heavy rain expected after sunset, with a mysterious smell of pancakes. Stay alert and keep a safe distance from suspicious clouds.</li>
      <li>Attention residents: across the desert a strange feeling of déjà vu beneath a perfectly clear sky, with a possible shower of rubber ducks. Travel carefully, and do not challenge the wind.</li>
      <li>The weather service warns: in the mountains freezing temperatures accompanied by unexpected snow, with several confused pigeons. Residents should stay indoors and avoid making important decisions.</li>
      <li>Meteorologists report: along the Great Lakes an overwhelming sense of regret beneath clouds shaped like question marks, with a possible shower of rubber ducks. Keep an umbrella nearby and trust absolutely no clouds.</li>
      <li>The weather service warns: in downtown New York unexpected snow expected after sunset, with a mysterious smell of pancakes. Please remain calm; the forecast is also confused.</li>
      <li>Today&#x27;s forecast: along the Great Lakes scattered confusion beneath a perfectly clear sky, with the sudden appearance of tiny umbrellas. Travel carefully, and do not challenge the wind.</li>
      <li>Today&#x27;s forecast: through the Midwest patches of fog mixed with unearned confidence, with unusually dramatic geese. Travel carefully, and do not challenge the wind.</li>
      <li>Meteorologists report: in the mountains unexpected snow mixed with collective anxiety, with a flock of birds flying in reverse. Good luck to everyone involved.</li>
      <li>Meteorologists report: across the desert heavy rain and a cold front with attitude, with unusually dramatic geese. Meteorologists recommend snacks and a backup plan.</li>
      <li>Breaking forecast: along the Great Lakes dramatic thunderstorms mixed with general uncertainty, with one very judgmental cloud. Please remain calm; the forecast is also confused.</li>
      <li>Meteorologists report: over the Atlantic coast a suspicious heat wave expected after sunset, with several confused pigeons. Stay alert and keep a safe distance from suspicious clouds.</li>
      <li>Attention residents: in the mountains unexpected snow expected after sunset, with several confused pigeons. Please remain calm; the forecast is also confused.</li>
      <li>Attention residents: over the Atlantic coast light drizzle mixed with scattered confusion, with the sudden appearance of tiny umbrellas. Good luck to everyone involved.</li>
      <li>Meteorologists report: through the Midwest mysterious hail mixed with collective anxiety, with a herd of invisible horses. Enjoy the sunshine while it lasts, if it lasts.</li>
      <li>Breaking forecast: over the Atlantic coast dramatic thunderstorms and a sharp drop in temperature, with reports of angry squirrels. Good luck to everyone involved.</li>
      <li>Meteorologists report: across the desert patches of fog expected after sunset, with reports of angry squirrels. Please remain calm; the forecast is also confused.</li>
      <li>The weather service warns: in the mountains dramatic thunderstorms expected after sunset, with a flock of birds flying in reverse. Residents should stay indoors and avoid making important decisions.</li>
      <li>Meteorologists report: along the Great Lakes strong winds mixed with general uncertainty, with unconfirmed sightings of flying furniture. Please remain calm; the forecast is also confused.</li>
      <li>Attention residents: in a small town outside Cleveland mysterious hail mixed with unearned confidence, with unconfirmed sightings of flying furniture. Residents should stay indoors and avoid making important decisions.</li>
      <li>Breaking forecast: through the Midwest light drizzle and a cold front with attitude, with the sudden appearance of tiny umbrellas. Stay alert and keep a safe distance from suspicious clouds.</li>
      <li>Meteorologists report: over the Atlantic coast unseasonable warmth accompanied by a suspicious heat wave, with one very judgmental cloud. Keep an umbrella nearby and trust absolutely no clouds.</li>
      <li>Attention residents: through central Illinois aggressive sunshine mixed with an overwhelming sense of regret, with a possible shower of rubber ducks. Stay alert and keep a safe distance from suspicious clouds.</li>
      <li>Attention residents: along the Great Lakes aggressive sunshine mixed with scattered confusion, with the sudden appearance of tiny umbrellas. Keep an umbrella nearby and trust absolutely no clouds.</li>
      <li>The weather service warns: along the Great Lakes a cold front with attitude accompanied by aggressive sunshine, with one very judgmental cloud. Keep an umbrella nearby and trust absolutely no clouds.</li>
      <li>The weather service warns: over the Atlantic coast heavy rain expected after sunset, with reports of angry squirrels. Meteorologists recommend snacks and a backup plan.</li>
      <li>Breaking forecast: in downtown New York aggressive sunshine and temperatures that feel personally insulting, with the sudden appearance of tiny umbrellas. Stay alert and keep a safe distance from suspicious clouds.</li>
      <li>Breaking forecast: through central Illinois sideways rain and a sharp drop in temperature, with the sudden appearance of tiny umbrellas. Travel carefully, and do not challenge the wind.</li>
      <li>The weather service warns: in a small town outside Cleveland mild conditions accompanied by unexpected snow, with reports of angry squirrels. Enjoy the sunshine while it lasts, if it lasts.</li>
      <li>The weather service warns: over the Atlantic coast a sharp drop in temperature accompanied by light drizzle, with one very judgmental cloud. Travel carefully, and do not challenge the wind.</li>
      <li>The weather service warns: across the desert patches of fog mixed with unearned confidence, with reports of angry squirrels. Stay alert and keep a safe distance from suspicious clouds.</li>
      <li>Meteorologists report: in the mountains collective anxiety beneath clouds shaped like question marks, with one very judgmental cloud. Enjoy the sunshine while it lasts, if it lasts.</li>
      <li>Meteorologists report: over the Atlantic coast unexpected snow expected after sunset, with unconfirmed sightings of flying furniture. Residents should stay indoors and avoid making important decisions.</li>
      <li>Today&#x27;s forecast: through the Midwest general uncertainty beneath low-hanging purple clouds, with a possible shower of rubber ducks. Travel carefully, and do not challenge the wind.</li>
      <li>The weather service warns: in downtown New York mysterious hail and freezing temperatures, with unconfirmed sightings of flying furniture. Please remain calm; the forecast is also confused.</li>
      <li>Breaking forecast: through the Midwest sideways rain mixed with general uncertainty, with several confused pigeons. Stay alert and keep a safe distance from suspicious clouds.</li>
      <li>Breaking forecast: across the desert collective anxiety beneath a perfectly clear sky, with a mysterious smell of pancakes. Keep an umbrella nearby and trust absolutely no clouds.</li>
      <li>Attention residents: across Chicago dramatic thunderstorms and unseasonable warmth, with a herd of invisible horses. Stay alert and keep a safe distance from suspicious clouds.</li>
      <li>Today&#x27;s forecast: in the mountains dramatic thunderstorms and a sharp drop in temperature, with unconfirmed sightings of flying furniture. Enjoy the sunshine while it lasts, if it lasts.</li>
      <li>Attention residents: through central Illinois a suspicious heat wave and temperatures that feel personally insulting, with a flock of birds flying in reverse. Please remain calm; the forecast is also confused.</li>
      <li>Attention residents: along the Great Lakes patches of fog expected after sunset, with unusually dramatic geese. Meteorologists recommend snacks and a backup plan.</li>
      <li>Breaking forecast: along the Great Lakes mysterious hail and temperatures that feel personally insulting, with reports of angry squirrels. Keep an umbrella nearby and trust absolutely no clouds.</li>
      <li>Today&#x27;s forecast: along the Great Lakes a sharp drop in temperature accompanied by unexpected snow, with several confused pigeons. Travel carefully, and do not challenge the wind.</li>
    </ol>
  </details>
  <p>The archive contains the original Tracery outputs. The interactive generator was reconstructed from those outputs with ChatGPT; it does not use the original grammar.</p>
</section>
<script>
(function () {
  const originals = Array.from(document.querySelectorAll('#weather-archive li'), el => el.textContent);
  const rules = [["Breaking forecast:", "Today's forecast:", "Attention residents:", "Meteorologists report:", "The weather service warns:"], ["through the Midwest heavy rain expected after sunset", "over the Atlantic coast dramatic thunderstorms mixed with scattered confusion", "over the Atlantic coast a cold front with attitude accompanied by unexpected snow", "across the desert sideways rain mixed with an overwhelming sense of regret", "in a small town outside Cleveland unexpected snow mixed with a strange feeling of déjà vu", "in downtown New York a suspicious heat wave expected after sunset", "along the Great Lakes patches of fog expected after sunset", "through central Illinois dramatic thunderstorms expected after sunset", "in Ohio mysterious hail and freezing temperatures", "in a small town outside Cleveland aggressive sunshine expected after sunset", "in a small town outside Cleveland sideways rain and a sharp drop in temperature", "across Chicago a strange feeling of déjà vu beneath clouds shaped like question marks", "through the Midwest heavy rain mixed with scattered confusion", "in downtown New York heavy rain and temperatures that feel personally insulting", "along the Great Lakes patches of fog mixed with scattered confusion", "in a small town outside Cleveland heavy rain expected after sunset", "across the desert patches of fog and temperatures that feel personally insulting", "in the mountains freezing temperatures accompanied by heavy rain", "along the Great Lakes heavy rain expected after sunset", "across the desert a strange feeling of déjà vu beneath a perfectly clear sky", "in the mountains freezing temperatures accompanied by unexpected snow", "along the Great Lakes an overwhelming sense of regret beneath clouds shaped like question marks", "in downtown New York unexpected snow expected after sunset", "along the Great Lakes scattered confusion beneath a perfectly clear sky", "through the Midwest patches of fog mixed with unearned confidence", "in the mountains unexpected snow mixed with collective anxiety", "across the desert heavy rain and a cold front with attitude", "along the Great Lakes dramatic thunderstorms mixed with general uncertainty", "over the Atlantic coast a suspicious heat wave expected after sunset", "in the mountains unexpected snow expected after sunset", "over the Atlantic coast light drizzle mixed with scattered confusion", "through the Midwest mysterious hail mixed with collective anxiety", "over the Atlantic coast dramatic thunderstorms and a sharp drop in temperature", "across the desert patches of fog expected after sunset", "in the mountains dramatic thunderstorms expected after sunset", "along the Great Lakes strong winds mixed with general uncertainty", "in a small town outside Cleveland mysterious hail mixed with unearned confidence", "through the Midwest light drizzle and a cold front with attitude", "over the Atlantic coast unseasonable warmth accompanied by a suspicious heat wave", "through central Illinois aggressive sunshine mixed with an overwhelming sense of regret", "along the Great Lakes aggressive sunshine mixed with scattered confusion", "along the Great Lakes a cold front with attitude accompanied by aggressive sunshine", "over the Atlantic coast heavy rain expected after sunset", "in downtown New York aggressive sunshine and temperatures that feel personally insulting", "through central Illinois sideways rain and a sharp drop in temperature", "in a small town outside Cleveland mild conditions accompanied by unexpected snow", "over the Atlantic coast a sharp drop in temperature accompanied by light drizzle", "across the desert patches of fog mixed with unearned confidence", "in the mountains collective anxiety beneath clouds shaped like question marks", "over the Atlantic coast unexpected snow expected after sunset", "through the Midwest general uncertainty beneath low-hanging purple clouds", "in downtown New York mysterious hail and freezing temperatures", "through the Midwest sideways rain mixed with general uncertainty", "across the desert collective anxiety beneath a perfectly clear sky", "across Chicago dramatic thunderstorms and unseasonable warmth", "in the mountains dramatic thunderstorms and a sharp drop in temperature", "through central Illinois a suspicious heat wave and temperatures that feel personally insulting", "along the Great Lakes mysterious hail and temperatures that feel personally insulting", "along the Great Lakes a sharp drop in temperature accompanied by unexpected snow"], ["a flock of birds flying in reverse", "a mysterious smell of pancakes", "several confused pigeons", "the sudden appearance of tiny umbrellas", "unusually dramatic geese", "a possible shower of rubber ducks", "unconfirmed sightings of flying furniture", "one very judgmental cloud", "a herd of invisible horses", "reports of angry squirrels"], ["Good luck to everyone involved.", "Enjoy the sunshine while it lasts, if it lasts.", "Meteorologists recommend snacks and a backup plan.", "Stay alert and keep a safe distance from suspicious clouds.", "Travel carefully, and do not challenge the wind.", "Residents should stay indoors and avoid making important decisions.", "Keep an umbrella nearby and trust absolutely no clouds.", "Please remain calm; the forecast is also confused."]];
  const pick = items => items[Math.floor(Math.random() * items.length)];
  const output = document.getElementById('weather-output');
  document.getElementById('weather-new').addEventListener('click', function () {
    output.textContent = pick(rules[0]) + ' ' + pick(rules[1]) + ', with ' + pick(rules[2]) + '. ' + pick(rules[3]);
  });
  document.getElementById('weather-original').addEventListener('click', function () {
    output.textContent = pick(originals);
  });
})();
</script>




## Reflection

Process Documentation

For this project, I created an absurd weather report generator using Tracey. I chose this
idea because weather forecasts usually follow a predictable format, which made it
interesting to experiment with combining realistic weather conditions with unexpected
and unrealistic details. I built the generator using different grammar rules that control
how the forecasts are created. My grammar included categories such as locations,
weather conditions, temperatures, emotions, descriptions of the sky, unexpected
events, and advice for residents. I created more than ten different symbols, each
containing multiple possible phrases. The generator uses these rules to combine
different phrases into complete weather reports.
I controlled the vocabulary, categories, and structure of the forecasts, while Tracery
randomly selected combinations from the available options. This allowed me to
influence the type of content being produced without having to write every forecast
myself. I used the reroll feature to generate different combinations and see what types
of results the system could produce. I generated 60 different weather reports and saved
them so I could compare the results. Not every output was successful. Some forecasts
repeated similar ideas, while others did not create particularly interesting or funny
combinations.
I selected seven of my favorite results based on humor, surprise, originality, and
coherence. I wanted my final selections to be different from one another while still
following the general structure of a weather report. This project showed me how a
simple set of rules can produce many different results. It also showed me that
generating content is only one part of the creative process. Choosing what results to
keep requires human judgment and decision making.

Artist Statement

My project explores what creativity means when machines can generate endless ideas.
I created an absurd weather report generator that combines realistic weather forecasts
with unexpected events, emotions, and locations. Although the generator follows a set
of rules, the results can be surprising, humorous, and unrealistic.
Chapter 7 discusses how generative systems use rules to produce variations and how
curation becomes an important part of the creative process. My project demonstrates
this idea because I created the rules that controlled what the generator could produce,
but I did not directly write every forecast. I made creative decisions when choosing the
categories, selecting the vocabulary, and deciding how different phrases could be
combined.
One of the most important parts of my project was selecting seven results from the 60
generated forecasts. Not every result was equally interesting. Some were repetitive,
while others created unexpected combinations that made me laugh. I selected my
favorites based on humor, originality, surprise, and variety. This shows me that
generating something does not automatically make it creative or meaningful. I also
experienced the exhaustion of novelty. Since the generator could continue producing
different combinations, it became difficult to know when to stop. I realized that
generating more results would not necessarily make my project better.
I believe that creativity comes from more than simply producing something new. AI can
generate possibilities, but humans give those possibilities direction through their choices
and judgements.

## Attribution & AI Use

I used Tracey which is a browser based text generation tool. I created
the grammar rules and word choices that controlled the generated reports.
