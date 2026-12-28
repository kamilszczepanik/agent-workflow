# Sources: which limits really stop spending

All pages are official provider documentation, checked on **28 December 2026**. These facts change often, so the prompt tells the agent to check them again. If a row here disagrees with the linked page, trust the page.

"Stops" means the provider blocks, pauses or suspends usage. Almost none of it is instant: a fast loop can pass the limit before it reacts.

## Clouds

| Provider | Really stops | Only notifies, or not covered | Source |
| --- | --- | --- | --- |
| Google Cloud | Spend caps in budgets pause new usage of one service in one project. Listed services: Gemini API, Gemini Enterprise Agent Platform (formerly Vertex AI), Cloud Run, Cloud Run functions. Enforcement is not instant and overage is billed. | An alerts-only budget does not cap usage. The first message can take several hours. **Cloud Logging is not on the spend cap list.** | [Spend caps](https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps), [Budgets](https://docs.cloud.google.com/billing/docs/how-to/budgets) |
| Google Cloud, whole project | You can build a function that turns billing off when a budget message arrives. It stops every service in the project, there is a delay, and "resources might be irretrievably deleted". | Not a setting. You deploy it yourself. | [Disable billing](https://docs.cloud.google.com/billing/docs/how-to/disable-billing-with-notifications) |
| AWS | Budget actions can apply an IAM policy or a service control policy, or target chosen EC2 and RDS instances, automatically or after approval. An AI cost budget can block new Amazon Bedrock requests, if it is created in the management account of an organization. | A normal budget notifies. Its data updates up to three times a day, and costs can pass the threshold before the message. | [Budget actions](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-controls.html), [Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html), [Bedrock blocking](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-action-block-bedrock.html) |
| AWS free account plan | No charges. The account closes when the credits or the six months end. | The paid plan bills everything above the credits. | [Plans](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html) |
| Azure | The spending limit exists for free accounts and subscriptions with monthly credit. It equals the credit and cannot be changed. | **Pay-as-you-go and commitment plans cannot have a spending limit.** Budgets do not stop resources and are evaluated every 24 hours. | [Spending limit](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/spending-limit), [Budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets) |
| Azure logs | A daily cap on a Log Analytics workspace stops collection of billable logs for the rest of the day. | It can overshoot, and data above the cap is billed. Tables on the Auxiliary plan are not covered. | [Daily cap](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/daily-cap) |

## Platforms

| Provider | Really stops | Only notifies, or not covered | Source |
| --- | --- | --- | --- |
| Vercel (Pro, Enterprise Flexible Commitment) | A team or project budget with "Pause production deployments" turned on. | **A budget alone does not stop usage.** Existing preview deployments keep serving and billing while paused. AI Gateway is not paused. | [Spend Management](https://vercel.com/docs/spend-management) |
| Vercel AI Gateway | Budgets reject requests with 402. The request that crosses the limit can finish. | Usage on your own provider keys is excluded by default. | [AI Gateway budgets](https://vercel.com/docs/ai-gateway/observability-and-spend/budgets) |
| Supabase | Spend Cap, Pro plan only: blocks more usage of the covered items, such as egress, storage and log ingest. | Not covered: compute, branches, read replicas, point-in-time recovery, log drains and others. | [Cost control](https://supabase.com/docs/guides/platform/cost-control) |
| Cloudflare | Spending limits for Workers and for Durable Objects, set separately. Not instant. | Budget alerts "do not pause or limit usage". The limits do not include Workers AI, KV or R2. | [Spending limits](https://developers.cloudflare.com/billing/manage/spend-management/), [Budget alerts](https://developers.cloudflare.com/billing/manage/budget-alerts/) |
| Firebase | Spend caps for AI Logic, App Hosting, Cloud Functions and Extensions. | "Budget alerts do not pause services." Other products, such as Firestore, are not on the spend cap list. | [Avoid surprise bills](https://firebase.google.com/docs/projects/billing/avoid-surprise-bills) |
| Neon (Launch, Scale) | A spending limit with suspension on stops Postgres compute, Functions and Object Storage access. | In notification mode it only emails. | [Spending limits](https://neon.com/docs/introduction/spending-limit) |
| Railway | The hard limit takes all workloads offline. Minimum $10. | The custom email alert. | [Cost control](https://docs.railway.com/pricing/cost-control) |
| Render | The spend limit covers build pipeline minutes. | We found no documented limit for the whole workspace. | [Build pipeline](https://render.com/docs/build-pipeline) |
| Fly.io | We found no documented cap. | A spend alert "doesn't stop your Machines" and "doesn't cap your bill". | [Billing](https://docs.fly.io/about/billing) |
| Netlify (credit plans) | Projects pause when all credits are used. | With auto recharge on, it buys more credits instead. | [How credits work](https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/how-credits-work/), [Plans](https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/credit-based-pricing-plans/) |
| Upstash Redis (pay as you go) | A monthly budget per database caps the bill. | No budget for the whole account. | [Billing](https://upstash.com/docs/redis/overall/billing) |
| Trigger.dev Cloud | Billing limit for production, staging and preview. The default is no limit. | **Its `dev` environment is not affected by the limit.** Alerts only notify. | [Billing limits](https://trigger.dev/docs/billing-limits) |
| GitHub Actions | A budget with "Stop usage when budget limit is reached". | For licence products such as GitHub Team, a budget only alerts. | [Budgets](https://docs.github.com/en/billing/concepts/budgets-and-alerts), [Setup](https://docs.github.com/en/billing/how-tos/set-up-budgets) |

## AI APIs

| Provider | Really stops | Only notifies, or not covered | Source |
| --- | --- | --- | --- |
| OpenAI | A monthly limit with "Enforce a hard limit" on, for the organization, a project or a key. Can be passed slightly. | A spend alert: traffic continues. | [Spend limits](https://developers.openai.com/api/docs/guides/spend-limits) |
| Claude API | A monthly cap per tier. You can set a lower one for the organization or a workspace. | | [Rate limits](https://platform.claude.com/docs/en/api/rate-limits), [Workspaces](https://platform.claude.com/docs/en/manage-claude/workspaces) |
| Gemini API | A monthly cap per tier for the billing account. A cap per project, marked experimental. Data can lag by about 10 minutes. | | [Billing](https://aistudio.google.com/docs/billing) |

## Defaults that matter

| Fact | Source |
| --- | --- |
| Google Cloud Logging: $0.50 per GiB stored after the first 50 GiB per project per month. This includes up to 30 days of storage. | [Pricing](https://cloud.google.com/stackdriver/pricing) |
| Google Cloud: an exclusion filter controls what is stored, but it does not reduce use of the write API quota. | [Routing](https://docs.cloud.google.com/logging/docs/routing/overview) |
| Cloud Run: 100 instances maximum per revision by default. The maximum can be passed for a short time. | [Maximum instances](https://docs.cloud.google.com/run/docs/configuring/max-instances) |
| Cloud Run: minimum instances cost money while idle. The rate is lower with request-based billing and full with instance-based billing. | [Minimum instances](https://docs.cloud.google.com/run/docs/configuring/min-instances) |
| Amazon CloudWatch Logs are kept indefinitely by default. | [Log groups](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html) |
| AWS Lambda: reserved concurrency is also a maximum, at no extra charge. | [Concurrency](https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html) |
| AWS Lambda stops a recursive loop after about 16 runs in the same chain, on by default. It detects loops through SQS, S3, SNS and EventBridge custom buses, not through other services. | [Recursive loops](https://docs.aws.amazon.com/lambda/latest/dg/invocation-recursion.html) |
| BullMQ keeps completed and failed jobs unless you set `removeOnComplete` and `removeOnFail`. | [Auto-removal](https://docs.bullmq.io/guide/queues/auto-removal-of-jobs) |

Left out because the official page did not confirm it: the CloudWatch Logs price per GB, and the default state of the Supabase Spend Cap.
