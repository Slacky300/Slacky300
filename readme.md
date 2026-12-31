# Hi, I'm Rehman 👋

I'm a full-stack developer, and I like building the tools that other developers' code runs on.

<a href="https://distly.in"><img src="assets/build-log.svg" width="480" alt="An animated build log: deploy rehman-khan, install TypeScript, React, Next.js, Node.js, Postgres, Redis, Docker and AWS, build Distly, remove one Kubernetes cluster, live at distly.in"></a>

## What I'm building: Distly

[Distly](https://distly.in) puts static sites online from GitHub. Pick a repo, click deploy, watch the build live, and get your own link.

```mermaid
flowchart TB
    A[Your GitHub repo] --> B[Temporary container on AWS Fargate]
    B -- live logs --> C[Dashboard]
    B -- built files --> D[Private S3 bucket + CloudFront]
    D --> E[your-name.distly.in]
```

- **Each build gets its own container**, which is thrown away afterwards, because the code it runs belongs to someone else.
- **Going back is quick.** Older versions are kept, so a bad deploy doesn't need a rebuild.
- **It's a rewrite.** The first version was my final-year project and ran on Kubernetes. That meant looking after a cluster even when nobody was building anything.

**Want to try it?** It's free and invite-only. Message me on Discord (`rehman_khan_300`) with your GitHub username.

## Other things I've made

| Project | What it does | Built with |
|---|---|---|
| [StreamVault](https://github.com/Slacky300/StreamVault) | Downloads whole S3 folders as a ZIP by streaming them, so memory use stays low. Tested with a 50 GB+ folder on a server with only a 30 GB disk | TypeScript, Redis, S3 |
| [RealTimeEdify](https://github.com/Slacky300/REAL_TIME_EDIFY) | A document editor where several people type at once and see who's online | React, Node.js, Socket.IO, MongoDB |
| [Node Natter](https://github.com/Slacky300/NODE_NATTER) | Chat rooms with typing indicators and join/leave notices | React, Node.js, Socket.IO, MongoDB |
| [SafeSiren](https://github.com/Slacky300/WomenSafetyHackathonApp) | A hackathon app for sending distress signals and reporting incidents | JavaScript |

## What I work with

**Languages:** TypeScript, JavaScript, Python, SQL, C++<br>
**Web:** React, Next.js, Node.js, Express, Socket.IO, Tailwind CSS<br>
**Data:** PostgreSQL, Prisma, MongoDB, Redis<br>
**Cloud:** AWS, Docker, Kubernetes, GitHub Actions, Linux, Nginx
