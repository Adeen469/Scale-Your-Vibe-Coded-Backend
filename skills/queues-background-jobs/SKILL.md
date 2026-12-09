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

## BullMQ code: queue, worker, and job options

- Use this BullMQ example as the template, because it shows the queue, the worker, and every job option that matters in one place.

```js
import { Queue, Worker, QueueEvents } from "bullmq";
import IORedis from "ioredis";

const connection = new IORedis(process.env.REDIS_URL, { maxRetriesPerRequest: null });

// 1. The queue: named per job family, one queue per kind of work
const emailQueue = new Queue("emails", { connection });
const imageQueue = new Queue("images", { connection });

// 2. Enqueue with explicit options
await emailQueue.add(
  "welcome-email",
  { userId: 123, email: "adeen@example.com" },
  {
    jobId: "welcome-123",        // idempotency: same jobId = same job, never duplicated
    attempts: 3,                 // try at most 3 times, then dead-letter
    backoff: { type: "exponential", delay: 1000 }, // wait 1s, then 2s, then 4s
    delay: 5000,                 // wait 5s before the first attempt
    priority: 1,                 // 1 = highest priority (lower number wins)
    removeOnComplete: { age: 3600, count: 1000 }, // keep completed jobs 1h, max 1000
    removeOnFail: { age: 86400 },                  // keep failed jobs 24h for inspection
  }
);

// 3. The worker: concurrency limits how many jobs run at once
const worker = new Worker(
  "emails",
  async (job) => {
    await sendEmail(job.data.email, "Welcome!");
    return { sentAt: Date.now() };
  },
  { connection, concurrency: 10 } // 10 emails in parallel, no more
);

// 4. Events: log failures and dead-lettered jobs
const events = new QueueEvents("emails", { connection });
events.on("failed", ({ jobId, failedReason }) => {
  console.error(`Job ${jobId} failed: ${failedReason}`);
});
```

- Set `maxRetriesPerRequest: null` on the Redis connection, because BullMQ blocks on Redis and the default retry limit breaks it.
- Keep one queue per job family, because mixing emails and video encoding in one queue means a slow video job blocks every email behind it.
- Set `concurrency` per worker to match the downstream limit, meaning 10 for an email API with a 10/sec rate limit, and 2 for a CPU-heavy image job on a 2-core machine.

## Dead-letter queue config

- Limit attempts to 3–5 per job, meaning 3 for emails and webhooks, 5 for flaky third-party APIs, because a job that retries forever is a job that is stuck.
- Use exponential backoff with a base delay of 1,000 ms, meaning waits of 1 s, 2 s, 4 s, 8 s, because a failing service needs time to recover and a fixed 1 s retry hammers it.
- Name the dead-letter queue after its source, meaning `emails-dlq` for the `emails` queue and `images-dlq` for the `images` queue, because a DLQ named `dlq` tells you nothing about what died.
- Move the job to the DLQ automatically after the last attempt, because a failed job must be visible, not silently dropped.
- Alert on DLQ depth, meaning a Slack or email alert when `emails-dlq` passes 10 jobs, and a page when it passes 100, because a dead job is a user who did not get what they paid for.
- Inspect the DLQ daily and either fix and requeue or delete, because a DLQ that grows without bound is a backlog of broken promises.
- Keep failed jobs for 24 hours (`removeOnFail: { age: 86400 }`), because the payload is the evidence you need to debug the failure.
- Never auto-retry a DLQ job on a timer, because a job that failed 5 times will fail a 6th time unless something changed.

## Priority handling

- Use three priority levels, meaning 1 = high, 5 = medium, 10 = low, because three levels are enough to reason about and ten levels are not.
- Give password-reset and payment emails priority 1, because a user waiting to log in or pay cannot wait behind a newsletter.
- Give welcome emails and receipts priority 5, because they matter but nobody is blocked waiting for them.
- Give weekly digests, reports, and thumbnail generation priority 10, because they can wait minutes without anyone noticing.
- Add a starvation guard, meaning a low-priority job that has waited more than 10 minutes gets promoted to priority 5, and one that has waited more than 30 minutes gets promoted to priority 1, because a queue that only serves high-priority work starves everything else.
- Cap high-priority jobs at 20% of worker concurrency, meaning 2 of 10 workers are reserved for low-priority work, because a flood of high-priority jobs must not stop the queue entirely.
- Never use priority as a substitute for a separate queue, because a video-encoding job with priority 1 still blocks the email queue if they share a worker.

## Idempotency keys

- Give every job a unique idempotency key, meaning `welcome-123` for user 123's welcome email and `charge-ord-789` for order 789's payment, because retries, restarts, and duplicates all run jobs twice.
- Use the business key, not a random UUID, meaning the order ID or the user ID, because the same business event must always produce the same key.
- Store the result with the key, meaning a completed job writes `{ key, result, finishedAt }` to Redis or the database, so a duplicate job returns the stored result instead of doing the work again.
- Check the key before doing the work, meaning the worker looks up `idempotency:charge-ord-789` first and skips the charge if it exists, because the check must happen before the side effect, not after.
- Keep idempotency records for 24–72 hours, because a duplicate arriving after 3 days is a new event, not a retry.
- Make the key cover the full request, meaning the amount and the recipient as well as the ID, because the same order ID with a different amount is a different charge.
- Never reuse a key across job types, because `welcome-123` and `receipt-123` are different jobs that happen to share a user.

## Worked example: signup → welcome email + thumbnail pipeline

- A user signs up, and the request must return in under 200 ms, so all slow work goes to queues.
- The signup handler writes the user to the database (40 ms), enqueues a `welcome-email` job on the `emails` queue with `jobId: "welcome-123"`, `attempts: 3`, `backoff: exponential 1 s`, `priority: 5`, and enqueues a `generate-thumbnails` job on the `images` queue with `jobId: "thumbs-123"`, `attempts: 5`, `priority: 10`, then returns 201 in ~60 ms total.
- The email worker picks up the welcome job within 1 second, sends the email via the email API (800 ms), and marks the job complete; on a transient API failure it retries after 1 s, then 2 s, then moves to `emails-dlq` and alerts.
- The image worker picks up the thumbnail job within 5 seconds, downloads the uploaded avatar (300 ms), generates 3 sizes — 64 px, 256 px, 1024 px — at ~400 ms each (1.2 s total), uploads them to storage (600 ms), and writes the URLs to the database, finishing in ~2.5 s.
- If the same signup request is retried, the `jobId` deduplicates both jobs, so the user gets exactly one welcome email and one set of thumbnails.
- If the thumbnail job fails 5 times, it lands in `images-dlq`, the alert fires at depth 10, and the user still has a working account with a default avatar, because a failed thumbnail must never block signup.
- End-to-end timings: request returns in ~60 ms, welcome email lands in ~2 s, thumbnails are ready in ~8 s, and a total failure of the email service delays the email by at most the backoff chain (1 s + 2 s + 4 s = 7 s) before the DLQ alert.

## Pass/fail checklist

- [ ] No slow work (email, images, AI, webhooks, exports) runs inside a request; every one is a queued job.
- [ ] One queue per job family, with `concurrency` set to match the downstream limit.
- [ ] Every job has `attempts` of 3–5, exponential backoff from a 1,000 ms base delay, and a DLQ named `<queue>-dlq`.
- [ ] DLQ alerting is set: alert at depth 10, page at depth 100, failed jobs kept 24 hours.
- [ ] Priorities use 1 = high, 5 = medium, 10 = low, with a starvation guard promoting jobs after 10 and 30 minutes.
- [ ] Every job has an idempotency key built from the business ID, checked before the side effect, stored with the result for 24–72 hours.
- [ ] Queue depth, processing time, failure rate, and DLQ count are monitored, and workers scale when depth grows.
- [ ] A duplicate enqueue (same `jobId`) produces no duplicate side effect.

## Report the queue

- List every job with its trigger, its retry policy, and its idempotency key.
- List the queue depth, failure rate and dead-letter count.
- List the jobs that are still synchronous and the fix for each.
- End with a verdict, meaning the slow work is off the request path, or the list of endpoints that still block.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
