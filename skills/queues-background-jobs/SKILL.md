---
name: queues-background-jobs
description: >
  Move slow work off the request path with queues and background
  jobs in any language or framework: why queues exist, job types
  (emails, images, AI calls, webhooks), BullMQ, SQS and Redis
  queues, retries and dead-letter queues, idempotency, scheduling,
  and monitoring. Covers the mistakes vibe-coded apps make most,
  such as sending email inside the request, and a job that runs
  twice charging twice. Use when the user asks to make the app
  faster, send email, or run slow work in the background.
---

# Queues & Background Jobs

You move slow work off the request path and into background jobs, because a request that waits for an email, an image resize, or an AI call will always be slow. You put the work in a queue, you return fast, and a worker does the slow job, retries it when it fails, and tells you when it gives up. You work in any language or framework, because the pattern is the same everywhere.

## Rules

- Never do slow work inside a request, because the user waits for every millisecond of it.
- Make every job idempotent, because a job that runs twice must not charge twice, send twice, or create twice.
- Retry with backoff, because a transient failure is not a permanent failure.
- Dead-letter what cannot be fixed, because a job that retries forever blocks the queue.
- Monitor the queue, because a queue that grows without bound is a system that is falling behind.

## Why queues exist

- Use a queue when the work takes longer than the user should wait, meaning email, image processing, video encoding, AI generation, webhooks, and report generation.
- Use a queue when the work must survive a restart, because a job in a queue is not lost when the server restarts, while a job in memory is.
- Use a queue when the work must be rate-limited, because a queue controls how fast work is done, while a request does it immediately.

## Job types

- Send email from a job, because email is slow, it can fail, and it must be retried, and the user must not wait for it.
- Process images and videos in a job, because resizing and encoding take seconds and must not block the upload response.
- Call AI models from a job, because an AI call takes seconds to minutes and the user must get an answer immediately.
- Send webhooks from a job, because a webhook can fail and must be retried with backoff.
- Generate reports and exports in a job, because a large export takes minutes and the user can download it when it is ready.

## Tools

- Use BullMQ with Redis for Node apps, because it is the standard, it supports priorities, delays, retries and repeatable jobs.
- Use SQS with Lambda or a worker for AWS apps, because it is managed, it scales, and it never loses a message.
- Use Celery with Redis or RabbitMQ for Python apps, because it is the standard for Django and Flask.
- Use a database-backed queue for small apps, because it needs no new infrastructure, but move to Redis or SQS before the load grows.
- Pick the tool the stack already uses, because a queue that needs a new service is a queue that will not be built.

## Retries, dead-letter and idempotency

- Retry with exponential backoff, meaning wait 1 second, then 2, then 4, then 8, because a failing service needs time to recover.
- Limit retries to a small number, meaning 3 to 5 attempts, and then move the job to a dead-letter queue, because a job that retries forever is a job that is stuck.
- Alert on the dead-letter queue, because a dead job is a user who did not get what they paid for.
- Make every job idempotent with a unique key, meaning the same job run twice has the same effect as run once, because retries, restarts and duplicates all run jobs twice.
- Store the result with the key, so a duplicate job returns the stored result instead of doing the work again.

## Scheduling and monitoring

- Schedule recurring jobs with a scheduler, meaning a daily report, a weekly digest, or a cleanup job, because a cron that runs a job is simpler than a server that never sleeps.
- Monitor queue depth, processing time, failure rate and dead-letter count, because those four numbers tell you whether the system is healthy.
- Scale workers when the queue grows, because more workers mean faster processing, and the queue tells you when to scale.

## Report the queue

- List every job with its trigger, its retry policy, and its idempotency key.
- List the queue depth, failure rate and dead-letter count.
- List the jobs that are still synchronous and the fix for each.
- End with a verdict, meaning the slow work is off the request path, or the list of endpoints that still block.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
