## Hi, I'm Ilmari

[![Website](https://img.shields.io/badge/Website-ilmarivahteristo.com-39d98a?logo=gnometerminal&logoColor=39d98a&labelColor=0d1117)](https://ilmarivahteristo.com/?utm_source=github)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ilmari%20Vahteristo-blue?logo=linkedin)](https://www.linkedin.com/in/ilmariv/)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-papers-4285F4?logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=cN6lZe8AAAAJ)
[![Email](https://img.shields.io/badge/Email-i.vahteristo%40gmail.com-red?logo=gmail&logoColor=white)](mailto:i.vahteristo@gmail.com)

I'm a computer vision and ML engineer from Finland. I like hard problems that don't have a good answer yet, and I like it even more when the solution ends up working in the real world. Here are some of the projects I've had the most fun with.

### Projects

[Moska](https://moska.eu/) is a Finnish card game. I made an AI player for it in my BSc thesis in 2023, and this year I came back to it, made a new website and improved the AI. You can play against it at moska.eu. I also tested how well LLMs play a game they have basically no data on. The best one got close to a beginner human, so my thesis bot is still safe. ([engine](https://github.com/ilmari99/MoskaEngine))

[polygate](https://github.com/ilmari99/polygate) is an MCP server that lets LLMs research and trade on Polymarket. You can point Claude, Cursor or VS Code at it, and your agent can read markets, prices and your account, and place trades. There is also a [read-only version](https://github.com/ilmari99/polygate-connector) that doesn't need a login.

[Spherical codes](https://github.com/ilmari99/Spherical-code-solver) is the problem of placing points on a multidimensional sphere as far from each other as possible. I worked on it for most of 2026, and my annealing solver broke thousands of records on [spherical-codes.org](https://spherical-codes.org/). ([paper](https://arxiv.org/abs/2610.19988))

In Kaggle's [LLM 20 Questions](https://github.com/ilmari99/kaggle-llm-20-questions) competition, an LLM running locally on a 16 GB GPU had to play 20 Questions against other bots. I used an 8-bit Llama 3.1 8B with a hand-coded tree for the first questions and a chain-of-thought prompt, since reasoning models hadn't been released yet.

My [website](https://ilmarivahteristo.com/?utm_source=github) looks like a terminal, but you click the commands instead of typing them. You can also grab the letters and pull the lines apart. It has an AI that answers questions about me, and I read the chats.

### Unfinished projects (private for now)

A JEPA world model that I coded from scratch. There is no policy network, the actions are optimized with gradient descent through the model. It solved pole balancing and mountain car, but I never got the bipedal walker to work, and I still don't know why. I plan to get back to it.

A hockey tracker for my Garmin watch. Garmin's hockey app basically only records heart rate, and GPS doesn't work inside a rink, so I trained a model to estimate my speed and whether I'm on the ice from the watch's IMU data.

### How I code now

I analyzed over 40,000 of my own code edits from the last 4.5 years. In 2022 about 5% of them were AI generated or copied, and by mid 2026 it was nearly 90%. Nowadays most of what I write is Markdown and LaTeX, not code. ([post](https://www.linkedin.com/feed/update/urn:li:activity:7524097559817052161/))

More about my work, papers and CV is on [my website](https://ilmarivahteristo.com/?utm_source=github). I'm based in Helsinki and open to new roles and contract work.
