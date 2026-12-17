## Hi, I'm Ilmari

[![Website](https://img.shields.io/badge/Website-ilmarivahteristo.com-39d98a?logo=gnometerminal&logoColor=39d98a&labelColor=0d1117)](https://ilmarivahteristo.com/?utm_source=github)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ilmari%20Vahteristo-blue?logo=linkedin)](https://www.linkedin.com/in/ilmariv/)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-papers-4285F4?logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=cN6lZe8AAAAJ)
[![Email](https://img.shields.io/badge/Email-i.vahteristo%40gmail.com-red?logo=gmail&logoColor=white)](mailto:i.vahteristo@gmail.com)

Computer vision and ML engineer from Finland. I like working broadly on many types of problems, and I always have a side project or two.

### Projects

[Moska](https://moska.eu/) is a Finnish card game. I made an AI player for it in my BSc thesis in 2023, and this year I came back to it, made a new website and improved the AI. You can play against it at [moska.eu](https://moska.eu/), the code for the updated page is not public. I also made Moska in to an LLM benchmark, since Moska is such a small game that LLMs dont have any data on it and have to think about the decisions from rules only [post](https://www.linkedin.com/feed/update/urn:li:activity:7524097559817052161/). [The 2022 engine](https://github.com/ilmari99/MoskaEngine) and [the 2022 website](https://github.com/LeeviKamarainen/Moska).

[polygate](https://github.com/ilmari99/polygate) is an MCP server that lets LLMs research and trade on Polymarket. You can point your agent at it, and your agent can read markets, prices and your account, and even place trades. There is also a [Claude connector, read-only version](https://github.com/ilmari99/polygate-connector) that doesn't need a login. I have a persistent autonomous agent session trading on polymarket, using polygate, projected to reach 100% CAGR.

[Spherical codes](https://github.com/ilmari99/Spherical-code-solver) is the problem of placing points on a multidimensional sphere as far from each other as possible. I wrote a paper on my annealing solver, which broke >5000 records on [spherical-codes.org](https://spherical-codes.org/) on 9/2026. ([paper](https://arxiv.org/abs/2610.19988))

In Kaggle's [LLM 20 Questions](https://github.com/ilmari99/kaggle-llm-20-questions) competition, an LLM running locally on a 16 GB GPU had to play 20 Questions against other bots. I used an 8-bit Llama 3.1 8B, with a hand-coded tree for the first questions and a chain-of-thought prompt, since reasoning models hadn't been released yet. Gold, 7th/836.

My [website](https://ilmarivahteristo.com/?utm_source=github) is also public. It has a terminal like UI, with [pretext](https://github.com/chenglou/pretext) effects: You can grab the letters and pull the lines apart. I also wrote 20 pages of context, and put in an AI that can answers questions about me, and my projects.

### Unfinished projects (private for now)

A JEPA world model, with model predictive control. There is no policy network, the actions are optimized with gradient descent through the model. It solved pole balancing and mountain car, but I never got the bipedal walker to work, and I still don't know why. I plan to get back to it.

A hockey tracker for my Garmin watch. Garmin's hockey app only records heart rate, and GPS doesn't work inside a rink, so I trained a model to estimate my speed and whether I'm on the ice from the watch's IMU data. I recorded games, followed where I am in the rink at each step by replaying and tracking me with a mouse, and calculating my metric position using the rinks geometry. I then fitted a GBM model to estimate whether I am on-ice, and how fast I am moving.

More about my work, papers and CV is on [my website](https://ilmarivahteristo.com/?utm_source=github). I'm based in Helsinki and open to new roles and contract work.
