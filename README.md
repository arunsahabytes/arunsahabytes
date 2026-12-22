<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d0d,60:5c0011,100:c4002b&height=170&section=header&text=Arun%20Saha&fontColor=ffffff&fontSize=52&fontAlignY=38&desc=developer%20%C2%B7%20open%20source%20%C2%B7%20AI-assisted%20math&descAlignY=60&descSize=16" width="100%"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=E6283C&center=true&vCenter=true&width=640&lines=Developer+into+cloud+%2B+system+design;Turning+ideas+into+fun+practical+projects;Smart-home+hacks+%26+open-source+bug+hunting;AI-assisted+math+proofs%2C+every+step+checked" alt="typing intro"/>
</p>

<p align="center">
  <img src="https://i.giphy.com/YzV2ULC3LkpmhdGjXX.gif" width="170" alt="Pochita vibing"/><br/>
  <sub>Pochita pixel art by <a href="https://giphy.com/llla_luna">llla_luna</a></sub>
</p>

## What I do

- **Web:** MERN apps and APIs, deployed on AWS, plus small serverless tools on Cloudflare Workers
- **Smart home:** hacking my own appliances through their cloud APIs
- **Open source:** finding real bugs in big Python/C++ libraries and sending fixes
- **Math:** AI-assisted proofs of open conjectures, each checked with verification code before release
- **Learning:** Java, DSA every day, some C++

## Research

<sub>AI-assisted. I pick the problems, check each result with verification code, and only release what holds up.</sub>

| Result | Links |
|---|---|
| Exact fractional general position number of square grids (Conjecture 5.38, Chandran–Klavžar–Tuite survey) | [Preprint (DOI)](https://doi.org/10.5281/zenodo.24612793) · [Code](https://github.com/arunsahabytes/fractional-gp-grid) |
| Kitaev–Pyatkin Conjecture 8: generalized Mycielski graphs are semi-transitive iff G is bipartite | [Repo](https://github.com/arunsahabytes/mycielski-semi-transitive-proof) |
| Gorzkowska–Kwaśny Conjecture 10: sequential orderability of edge colourings | [Repo](https://github.com/arunsahabytes/sequential-orderability-proof) |
| Han–Xiong 1/2-conjecture for fractional Gaussian binomial coefficients | [Repo](https://github.com/arunsahabytes/han-xiong-half-conjecture) |
| Independent mutual-visibility: open problems of Tian, Bujtás and Klavžar | [Repo](https://github.com/arunsahabytes/independent-mv-open-problems) |

ORCID: [0009-0005-2346-4371](https://orcid.org/0009-0005-2346-4371)

## Open source

| Project | Bug | Status |
|---|---|---|
| tibs (bitstring's Rust core) | f16/bf16 packing rounded some values twice, giving the wrong neighbour | [PR #22](https://github.com/scott-griffiths/tibs/pull/22) · merged ✅ |
| ijson | C backend gives an array under a top-level `""` key the wrong prefix, so `items()` silently returns the wrong items | [PR #219](https://github.com/ICRAR/ijson/pull/219) · merged ✅ |
| openpyxl | Sheet names with an apostrophe (`Bob's Sheet`) get their quotes doubled again, so chart references point to a sheet that doesn't exist | [MR !477](https://foss.heptapod.net/openpyxl/openpyxl/-/merge_requests/477) · merged ✅ |
| openpyxl | `insert_rows`, `insert_cols`, `delete_rows` and `delete_cols` with `amount=0` silently wipe every cell from that point on | [MR !476](https://foss.heptapod.net/openpyxl/openpyxl/-/merge_requests/476) · merged ✅ |
| openpyxl | Saving a workbook with a chart sheet attaches names and print areas to the wrong sheet, so formulas can turn into `#NAME?` | [MR !478](https://foss.heptapod.net/openpyxl/openpyxl/-/merge_requests/478) · merged ✅ |
| whenever | Rust `total()` and `TimeDelta / TimeDelta` round twice, off by one unit past ~104 days | [PR #474](https://github.com/ariebovenberg/whenever/pull/474) · merged ✅ |
| fastjsonschema | Draft 04 schemas with `additionalItems: true` fail to compile | [PR #255](https://github.com/horejsek/python-fastjsonschema/pull/255) · merged ✅ |
| pandas | `pd.cut` drops the min/max value when the bin edge adjustment rounds it away | [PR #72450](https://github.com/pandas-dev/pandas/pull/72450) · merged ✅ |
| fpdf2 | `write_html` crashes on a two-row `<thead>` with `<th rowspan="2">` | [PR #2252](https://github.com/py-pdf/fpdf2/pull/2252) · merged ✅ |
| Apache Arrow | `split_pattern_regex` hangs on zero-width regex patterns | [PR #55843](https://github.com/apache/arrow/pull/55843) · open |
| SciPy | `invweibull` returns negative mean/variance when the moment doesn't exist | [PR #26902](https://github.com/scipy/scipy/pull/26902) · open |
| fastparquet | Hive partition values containing `/` or `=` are silently cut or broken on read | [PR #1008](https://github.com/dask/fastparquet/pull/1008) · open |
| pdfplumber | `crop()` leaves curve edges unclipped, so tables on a cropped page get ghost columns | [PR #1450](https://github.com/jsvine/pdfplumber/pull/1450) · open |

## Projects

- **[washer](https://github.com/arunsahabytes/washer)**: phone app for a Samsung washer with live 3D status and push alerts (Cloudflare Worker + SmartThings API)
- **[StoryVerse](https://github.com/arunsahabytes/StoryVerse)**: collaborative storytelling platform (MERN)
- **[sleep-cycle-app](https://github.com/arunsahabytes/sleep-cycle-app)**: sleep planner built on 90-minute cycles

## Stack

<p align="left">
  <img src="https://skillicons.dev/icons?i=js,react,nodejs,express,mongodb,aws,cloudflare,java,cpp,python,git&theme=dark" alt="stack"/>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:c4002b,40:5c0011,100:0d0d0d&height=90&section=footer" width="100%"/>
