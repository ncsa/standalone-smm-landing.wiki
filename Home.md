The **Social Media Macroscope (SMM)** is an open-source science gateway from NCSA that makes social media data collection, analytics, and visualization accessible to researchers and students of all levels of expertise.

- **Landing page:** <https://smm.ncsa.illinois.edu> (source: [ncsa/standalone-smm-landing](https://github.com/ncsa/standalone-smm-landing))
- **Try SMILE:** the [SMILE Playground](https://smile.smm.ncsa.illinois.edu) offers temporary space for experimentation; no data is kept beyond a day.
- **Contact:** [smm@lists.illinois.edu](mailto:smm@lists.illinois.edu)

## Tools

**SMILE (Social Media Intelligence and Learning Environment)** is one platform for social media data ingestion, analysis, and sharing. It collects real-time and historical data from Twitter, Reddit, and YouTube, and runs sentiment analysis, phrase mining, named entity recognition, topic modeling, machine learning classification, and network analysis on it.

**SMM Clowder** is a [Clowder](https://clowder.smm.ncsa.illinois.edu/) instance integrated with SMILE. SMILE can upload analysis outputs to Clowder so you can share, visualize, and manage access to them with collaborators.

**Legacy: BAE (Brand Analytics Environment)** compared the machine-learned personalities of Twitter users with those of consumer brands. It is not currently offered. Its Docker image is still on [Docker Hub](https://hub.docker.com/u/socialmediamacroscope) and its compose file is at [`smm-deployment/docker/bae`](https://github.com/ncsa/smm-deployment/tree/develop/docker/bae), but it depended on IBM Watson Personality Insights, which IBM has retired.

## Documentation

**Using SMILE**
- [FAQ](FAQ)

**Running SMILE yourself**
- [Run SMILE with Docker Compose](Run-SMILE-with-Docker-Compose): lightweight, single machine
- [Deploy SMILE on Kubernetes with Helm](Deploy-SMILE-on-Kubernetes-with-Helm): recommended for production

**Developing SMILE**
- [Contributing](Contributing)
- [Adding a New Analysis to SMILE](Adding-a-New-Analysis-to-SMILE)
- [Analysis Config File Reference](Analysis-Config-File-Reference)
- [SMILE Endpoints](SMILE-Endpoints)

## Code repositories

| Component | Repository |
|---|---|
| SMILE server | [ncsa/standalone-smm-smile](https://github.com/ncsa/standalone-smm-smile) |
| SMILE data server (GraphQL) | [ncsa/standalone-smm-smile-graphql](https://github.com/ncsa/standalone-smm-smile-graphql) |
| Analytics algorithms | [ncsa/standalone-smm-analytics](https://github.com/ncsa/standalone-smm-analytics) |
| Deployment (Docker Compose and Helm) | [ncsa/smm-deployment](https://github.com/ncsa/smm-deployment) |
| Landing page and this wiki | [ncsa/standalone-smm-landing](https://github.com/ncsa/standalone-smm-landing) |

Prebuilt images are published on Docker Hub under [socialmediamacroscope](https://hub.docker.com/u/socialmediamacroscope).

## Cite our work

- Wang, C., Kim, Y. W., Kooper, R., & Yun, J. (2023). *SMILE: A User-Friendly Science Gateway for Social Media Research and Collaboration.* Science Gateways 2023 (SG23), Pittsburgh, PA. <https://doi.org/10.5281/zenodo.10028454>
- Wang, C., Marini, L., Chin, C. L., Vance, N., Donelson, C., Meunier, P., & Yun, J. T. (2019). *Social Media Intelligence and Learning Environment: an Open Source Framework for Social Media Data Collection, Analysis and Curation.* 2019 15th International Conference on eScience (eScience), pp. 252–261. IEEE. <https://ieeexplore.ieee.org/document/9041717>
- Yun, J. T., Vance, N., Wang, C., Marini, L., Troy, J., Donelson, C., Chin, C. L., & Henderson, M. D. (2019). *The Social Media Macroscope: A science gateway for research using social media data.* Future Generation Computer Systems. <https://doi.org/10.1016/j.future.2019.10.029>
