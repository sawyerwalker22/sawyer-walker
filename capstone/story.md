---
layout: default
title: Data Story
permalink: /story/
---

<style>
  /* Match the capstone dashboard theme: navy, dark red, warm neutrals, Georgia */
  body { background: #f5f3ee; color: #1f2430; font-family: Georgia, "Times New Roman", serif; line-height: 1.6; }
  .wrapper { max-width: 980px; }
  .site-header { background: #14284b; border-top: 0; border-bottom: 5px solid #7d1d2c; }
  .site-header .site-title, .site-header .site-title:visited { color: #fff; font-family: Georgia, serif; font-weight: 400; letter-spacing: 0; }
  .site-nav .page-link, .site-nav .page-link:visited { color: #e8ecf3; font-family: Georgia, serif; }
  .site-nav .page-link:hover { color: #fff; }
  .site-nav .menu-icon svg path { fill: #fff; }
  .page-content h1 { color: #14284b; font-family: Georgia, serif; font-size: 36px; line-height: 1.2; margin-bottom: 6px; }
  .page-content h2 { color: #14284b; font-family: Georgia, serif; font-size: 24px; margin-top: 38px; }
  .page-content h2::after { content: ""; display: block; width: 46px; height: 3px; background: #7d1d2c; margin-top: 8px; }
  .page-content a { color: #2b5c9e; }
  .page-content p, .page-content li { font-size: 16.5px; }
  .page-content em { color: #4a4f5c; font-size: 14px; }
  .story-card { background: #fdfcfa; border: 1px solid #e3dfd6; border-top: 4px solid #7d1d2c; border-radius: 8px; padding: 18px 22px; margin: 18px 0; }
  .flourish-embed, .page-content iframe { background: #fdfcfa; border: 1px solid #e3dfd6 !important; border-radius: 8px; }
  .page-content hr { border: 0; border-top: 1px solid #e3dfd6; }
  .site-footer { background: #14284b; color: #e8ecf3; border-top: 5px solid #7d1d2c; }
  .site-footer a, .site-footer .footer-heading, .site-footer .contact-list, .site-footer p { color: #e8ecf3; }
</style>


# How AI Dependence Is Reshaping Business Decisions, and Who Bears the Cost

## Executive Summary

<div class="story-card" markdown="1">

As organizations lean on artificial intelligence to guide hiring, investment and everyday analysis, their decisions increasingly depend on tools that few people are trained to question. This project asks how that growing dependence is changing the trajectory of data-driven business decisions, and who carries its costs. To answer it, I combined government, academic and industry sources, including the Bureau of Labor Statistics, the Federal Reserve, Tufts University, McKinsey and the University of Washington, and built a seven-frame Flourish data story plus two interactive state maps in Python with Folium, weighing positive and negative evidence side by side to limit bias. The key insight is that AI is reshaping work faster than it is paying off: adoption and investment are high, but measurable profit gains remain rare, while the risks fall unevenly on entry-level workers, women in office and clerical jobs, and Black workers, whose unemployment exceeds that of recent college graduates in most states.

</div>

## How to Use This Page

<div class="story-card" markdown="1">

- **Data story:** Click the arrows at the top of the story, or press the right arrow key, to move through the seven frames. Hover over any bar or bubble to see its exact value and source note.
- **AI job risk map:** Hover over a state to see its share of jobs at risk, the estimated number of jobs, and the range from slow to fast AI adoption. Drag the map to see Alaska and Hawaii, and use **+** and **−** to zoom.
- **Unemployment map:** Use the box in the top-right corner of the map to switch between all workers, women, men, Black, Hispanic, White, and Asian American & Pacific Islander workers. Every group uses the same color scale, so the differences you see are real.

</div>

## The Data Story: Seven Frames

<div class="flourish-embed" data-src="story/3866500"><script src="https://public.flourish.studio/resources/embed.js"></script><noscript><img src="https://public.flourish.studio/story/3866500/thumbnail" width="100%" alt="Flourish data story: AI dependence and the trajectory of data-driven business decisions"></noscript></div>

## Where AI Job Risk Is Concentrated

Each shade of blue is a range of the share of a state's jobs at risk of AI displacement, from under 5% (lightest) to 7% or more (darkest). The U.S. average is about 6.2%.

<iframe src="{{ '/maps/ai_jobs_map.html' | relative_url }}" title="Interactive map of the estimated share of jobs at risk of AI displacement by U.S. state" style="width:100%; height:520px; border:0;" loading="lazy"></iframe>

*Source: Tufts University Digital Planet, American AI Jobs Risk Index (March 2026); National Partnership for Women & Families (2026).*

## Unemployment by Gender and Race

Each shade of red is a range of the unemployment rate for the group you select, from under 3% (lightest) to 8% or more (darkest). Recent college graduates nationally are at 5.6%.

<iframe src="{{ '/maps/unemployment_map.html' | relative_url }}" title="Interactive map of 2025 unemployment rates by U.S. state, by gender and race/ethnicity" style="width:100%; height:560px; border:0;" loading="lazy"></iframe>

*Source: Economic Policy Institute analysis of BLS data (2025); U.S. Bureau of Labor Statistics, preliminary 2025 state data; Federal Reserve Bank of New York (2026).*

---

**Explore further:** [View the full capstone dashboard]({{ '/capstone/' | relative_url }}) for the extended analysis, methodology and all [32 sources]({{ '/capstone/sources.html' | relative_url }}).
