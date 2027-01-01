# Hi, I'm Pranav

I'm a software engineer in Pune, India. I build integrations and data pipelines, mostly with Node.js, TypeScript and Python.

At LinkToAny, I designed a data engine on Kafka and AWS SQS that processes more than 1M jobs a week. I also own a production connector, from customer calls to production support.

## Featured project: DevFlow

DevFlow delivers webhooks reliably. It signs them, retries when the receiver is down, and records every attempt so you can replay events from a dashboard.

- **One slow endpoint no longer blocks the others.** With 50,000 deliveries queued, a healthy endpoint used to receive 0 of 20 events in 9 seconds. It now receives all 20 in 0.4 seconds.
- **Events survive a Kafka outage**, because they are saved to PostgreSQL first.
- **Built with** Node.js, PostgreSQL, Kafka, Redis, Docker, React and TypeScript, using Claude Code.

Code: [backend](https://github.com/PranavTerkar/p_backend) and [dashboard](https://github.com/PranavTerkar/p_ui)

## Open source

**AWS Powertools for Lambda (TypeScript):** I found and fixed a bug where one Kafka delete message made the parser reject a whole batch. See the [merged pull request](https://github.com/aws-powertools/powertools-lambda-typescript/pull/6312).

**Dreamshift (AI agents):** I found and fixed a time zone bug where the Slack sync missed evening mentions for people west of UTC. See the [merged pull request](https://github.com/dreamshiftdev/dreamshift/pull/9308).

## Tools I use

- **Backend:** Node.js, TypeScript, Python, Express.js, FastAPI
- **Data and infrastructure:** Kafka, AWS SQS, PostgreSQL, MySQL, MongoDB, Docker
- **Frontend:** React, Next.js

## Contact

[LinkedIn](https://www.linkedin.com/in/pranav-terkar-37818023a/) or [pranavterkar@gmail.com](mailto:pranavterkar@gmail.com)
