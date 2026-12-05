---
layout: default
title: Social Justice
permalink: /social-justice/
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
  .page-content .byline { color: #4a4f5c; font-size: 14px; font-style: italic; }
  .sj-card { background: #fdfcfa; border: 1px solid #e3dfd6; border-top: 4px solid #7d1d2c; border-radius: 8px; padding: 18px 22px; margin: 18px 0; }
  .flourish-embed, .page-content iframe { background: #fdfcfa; border: 1px solid #e3dfd6 !important; border-radius: 8px; }
  .page-content hr { border: 0; border-top: 1px solid #e3dfd6; }
  .site-footer { background: #14284b; color: #e8ecf3; border-top: 5px solid #7d1d2c; }
  .site-footer a, .site-footer .footer-heading, .site-footer .contact-list, .site-footer p { color: #e8ecf3; }
</style>

# Social Justice: AI, Hiring, and the Workers Who Bear the Cost

<p class="byline">Computational Social Justice Narrative · Sawyer R. Walker · M.S. Applied Data Science &amp; Analytics, Howard University</p>

## The Problem: Who Is Affected, and Why

AI is often described as neutral, but data is a record of the past, and the American labor market has a long history of deciding who gets seen, hired, and kept. As organizations depend on AI, that history is written into the systems that now make those decisions.

This narrative centers on Black workers and women of color, who face AI from two directions: they are more likely to be screened out by automated hiring tools, and they are concentrated in the jobs AI is most likely to change or replace.

The injustice is discrimination by AI hiring tools, built on top of long-standing inequality in the labor market: not new, but automated. In a classic field experiment, economists Marianne Bertrand and Sendhil Mullainathan sent identical resumes to employers and found that applicants with Eurocentric names received about 50% more callbacks than applicants with racially distinctive names ([Bertrand & Mullainathan, 2004, *American Economic Review*](https://www.aeaweb.org/articles?id=10.1257/0002828042002561)). Two decades later, University of Washington researchers found that three large language models ranking resumes favored Eurocentric names over racially distinctive names 85% of the time, favored female names only 11% of the time, and never favored a distinctively Black man's name over a Eurocentric man's name ([Wilson & Caliskan, 2024](https://www.washington.edu/news/2024/10/31/ai-bias-resume-screening-race-gender/)). Amazon scrapped a screener that learned to penalize the word "women's" ([Dastin, 2018, Reuters](https://www.reuters.com/article/us-amazon-com-jobs-automation-insight/amazon-scraps-secret-ai-recruiting-tool-that-showed-bias-against-women-idUSKCN1MK08G)).

Displacement compounds the problem. The National Partnership for Women & Families found that women make up 47% of the U.S. workforce but 83% of workers in the occupations most vulnerable to AI, and that women of color hold more than 30% of the 15 most vulnerable jobs while making up less than one-fifth of the workforce ([NPWF, 2026](https://nationalpartnership.org/news_post/new-analysis-more-than-30-percent-of-workers-in-the-most-ai-vulnerable-jobs-are-women-of-color/)). Sociologist Ruha Benjamin calls this pattern the "New Jim Code": technologies that appear objective while reproducing, and speeding up, existing discrimination (Benjamin, 2019, *Race After Technology*).

## The Findings: What the Data Shows

My analysis combined 2025 state unemployment data by race and gender (EPI and BLS) with Tufts University's American AI Jobs Risk Index across all 50 states and D.C.

The inequality is real, and it is everywhere. In 2025, Black unemployment was higher than white unemployment in every one of the 50 states and D.C. Nationally, the Black rate (6.8%) was exactly double the white rate (3.4%). Across states, the median Black-to-white ratio was 1.98, and in 25 states Black workers were at least twice as likely to be unemployed.

National averages hide the severity. Black workers' unemployment exceeded the 5.6% rate for recent college graduates in 35 states and D.C., reaching 10.7% in Michigan and 10.4% in Nevada.

Gender tells a different story. Women's and men's unemployment rates were close in most states; the gender disparity lies in who holds the jobs AI is most likely to change next: administrative and clerical work, where women of color are concentrated.

Geography does not explain the racial gap. The correlation between a state's AI job risk and its Black–white unemployment gap was weak (r = 0.24). This correlation is not statistically significant (p = 0.09, n = 51), so a state's AI job risk does not explain the size of its racial unemployment gap. Racial disparities appear in high- and low-risk states alike, pointing to a structural cause, the same pattern Bertrand and Mullainathan documented before AI existed.

My machine learning model points to the same workers. Trained on 784 occupations, it correctly identified 95% of high-risk occupations in held-out testing, with AI exposure and type of work driving its predictions. More than half of knowledge and office occupations were high risk, compared with under 1% of hands-on jobs, and office and administrative support, where women of color are concentrated, was among them.

### Bias Check: How My Models Account for Bias

My own work deserves the same scrutiny I apply to AI tools:

- Proxies remain: My model never sees race or gender, but occupation stands in for both, because who holds clerical work is shaped by gender and race. It can say which jobs are at risk, not which workers.
- Fairness by design: I removed simulation outputs that would leak the answer, weighted the smaller high-risk class so the model would not ignore it, and prioritized recall, because missing an at-risk job leaves its workers without a plan.
- Missing people: Many state estimates for Black, Hispanic and AAPI workers are imprecise, Native American and multiracial workers are largely absent, and unemployment rates miss people who have stopped looking for work.
- No intersectional state data: No public source reports AI job risk by state for women of color, so I could show where the risk is, not who holds it.
- Binary categories: Federal labor data records only "men" and "women," leaving out nonbinary workers.
- Who collects the data: Many AI figures come from industry surveys by firms that sell AI, so I paired them with government and academic sources.

## Advocacy and Recommendations: The Call to Action

AI should not be used to hire or restructure work without accountability for who it harms. I recommend five steps:

1. Require independent bias audits of hiring algorithms. New York City already requires them under [Local Law 144](https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page); states and federal agencies should follow, testing for race, gender *and* intersectional disparities before and after deployment.
2. Give applicants notice and recourse, including the right to request human review.
3. Fund reskilling where the risk is concentrated. Direct training dollars to administrative, clerical and customer-service workers, with outreach to women of color, before displacement happens.
4. Close the data gap. Agencies and researchers should publish AI exposure data by race, gender and state. Inequality that is not measured cannot be addressed.
5. Build AI literacy so staff question AI outputs and human judgment checks data-driven decisions.

## The Human Cost of Inaction

Behind every percentage point is a person: a qualified applicant whose resume was never read because of their name, or a clerical worker automated out without a path forward. If organizations adopt AI without auditing it, the technology will not just reflect old inequalities; it will scale them to millions of decisions at once. Data science can expose that pattern. It is our responsibility to make sure it also helps change it.

---

Related: [Data Story]({{ '/story/' | relative_url }}) · [Capstone Dashboard]({{ '/capstone/' | relative_url }}) · [All sources]({{ '/capstone/sources.html' | relative_url }})
