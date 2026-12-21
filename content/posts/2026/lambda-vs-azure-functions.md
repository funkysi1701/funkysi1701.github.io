+++
title = "Lambda vs Functions: AWS and Azure"
date = "2026-12-21T12:00:00Z"
year = "2026"
month = "2026-12"
author = "funkysi1701"
authorTwitter = "funkysi1701"
cover = "/images/2026/lambda-vs-azure-functions.jpg"
images = ['/images/2026/lambda-vs-azure-functions.jpg']
tags = ["Azure", "AWS", "Serverless", "DotNet", "Cloud", "DevOps"]
categories = ["tech"]
keywords = ["AWS Lambda", "Azure Functions", "serverless", "FaaS", "cloud comparison", ".NET"]
description = "I've used Azure Functions for years and AWS Lambda at work. How they package .NET, where each hurts, and when I would pick one."
showFullContent = false
readingTime = true
copyright = false
featured = false
draft = false
aliases = [
    "/lambda-vs-azure-functions",
    "/posts/lambda-vs-azure-functions",
    "/posts/2026/12/21/lambda-vs-azure-functions",
    "/2026/12/21/lambda-vs-azure-functions"
]
+++

I have been writing [Azure Functions](/posts/2017/azure-functions/) since the portal-first days. At work we are looking at AWS Lambda as part of some foundation work. I gave a tech talk on that recently. This is the write-up: what serverless buys you, how Azure Functions and AWS Lambda package .NET differently, where each one hurts, and how I think about choosing. It is a comparison, not a migration mandate.

After [comparing ACR and ECR](/posts/2026/acr-vs-ecr/), the serverless pair was the obvious follow-up. Side projects such as [Episode Atlas](https://www.episodeatlas.com/) still sit on Functions next to Blazor and Cosmos. Lambda shows up where the rest of the stack is already AWS.

## From a box to a contract

For a long time, running software meant owning a box. You patched the OS, renewed certificates, sized capacity for the worst Tuesday in November, and paid for CPU and memory whether anyone was clicking or not. Cloud VMs made the hardware someone else's problem. Plenty of teams kept the same mental model: a long-lived process, always on, sized for peak.

Serverless is not "no servers". It is a different contract. You ship small units of code tied to events. The platform runs them, scales them, and looks after the execution environment. You still own security, data, failure modes, and observability. You stop looking after the machine as the default answer for every workload.

Always-on hosting made sense for a long time. The trade-offs are familiar:

- **Idle cost.** You pay 24/7 when traffic is spiky, or quiet overnight.
- **Capacity guessing.** Size for peak, or pay for headroom you hope you need.
- **Operational toil.** Patches, runtime upgrades, and on-call for "the server".

Serverless answers with event-driven execution (HTTP, queues, timers, blobs, streams), elastic scale, often including scale-to-zero on consumption models, and a managed runtime. You deploy smaller handlers instead of babysitting a machine.

What you do not hand over is engineering judgement. Handlers should be stateless. State lives in databases, caches, and queues. Async work needs idempotency and a retry story. Scale-to-zero does not mean your VPC, messaging, or data layer stops costing money.

## Azure Functions: one app, many triggers

In Azure, a Function App is the host. Many functions share configuration, storage, a hosting plan, and monitoring. Each function is an entry point, a trigger (HTTP, queue, timer, blob, and so on), and optional bindings that wire inputs and outputs without a pile of glue code.

For modern .NET I use the isolated worker model. It is a plain .NET process. HTTP feels close to ASP.NET. Locally I use `local.settings.json` and Azure Functions Core Tools (`func start`). Managed identity is how the app reaches other Azure resources.

You deploy an app. Azure connects events to functions inside it. Bindings save the boilerplate.

That is why a personal API with one HTTP endpoint and a timer still feels comfortable on Functions. Consumption or Flex Consumption is usually enough. Premium is what I reach for when cold starts or private networking stop being theoretical. Dedicated means it is just running on an App Service plan you already pay for.

## AWS Lambda: many small artifacts

On AWS, one Lambda is its own deployable unit. A zip (or a container image), a handler entry point (`Assembly::Type::Method`), and an execution role in IAM. Triggers are separate resources: API Gateway routes, SQS subscriptions, EventBridge rules, stream mappings. On our team those live in Terraform.

You deploy many small artifacts and wire each route and trigger in infrastructure. The handler stays thin.

Adding one HTTP endpoint shows the cultural difference. On Azure: a new function class, publish the app, maybe an APIM policy. On AWS: a new `lambda/*_dotnet` project, register it in the build scripts, extend the Lambda and API Gateway Terraform, and build the zips before `terraform plan`. HTTP APIs feel "more Terraform". The .NET is not harder. Each integration is a first-class resource.

.NET support itself is solid, including native AOT and trimmed packages when the zip or the cold start pushes you that way. The mental model is still handler plus bootstrap, unless you deliberately put a web framework on top. Container images exist on both sides when a zip limit or a native dependency gets awkward.

Business logic and auth libraries can be shared. What diverges is the host contract and how you deploy.

## Same runtime, different packaging

Both platforms run short-lived .NET handlers. At a glance the handler code looks very similar. What changes is how much structure sits around each one.

| | Azure Functions | AWS Lambda |
| --- | --- | --- |
| Deploy unit | Function App (many functions) | One Lambda per function |
| HTTP | Routes on the app, or APIM | API Gateway integration |
| Handler contract | `HttpTrigger`, bindings | API Gateway v2 proxy types |
| Auth at the edge | APIM, Easy Auth, or keys | JWT authorizer on the HTTP API |
| Auth in the app | Middleware, `[Authorize]` | Shared auth libraries in the handler |
| IaC mental model | App, plan, and storage | API, each Lambda, role, and zip |
| Local dev | `func start` | Aspire, containers, emulators |
| Warm capacity | Premium / always ready | Provisioned concurrency |
| Scale to zero | Consumption and Flex | Yes |
| Private networking | VNet integration (Premium and above) | VPC configuration |

Pricing moves, so treat money as shape rather than a quote. Lambda bills requests and GB-seconds, and the free tier still covers a lot of hobby traffic. You pay extra if you reserve provisioned concurrency. Functions on Consumption or Flex bill per execution, with a storage account in the picture. Premium buys warm instances and VNet, and a higher baseline. There is no shared "Function App plan" on Lambda. Each function is its own unit.

For a tiny side project I often start on whichever cloud the rest of the app already uses. Lambda's free tier is hard to beat in isolation. Functions win when Static Web Apps, Key Vault, and managed identity are already there.

## What I showed in the talk

Same behaviour on both sides, deployed with Terraform, then clicked through in each portal. Not a hello-world HTTP sample. The shapes engineers actually argue about:

- `GET /random-number` — a random integer from 1 to 1,000,000
- `GET /random-weather` — a random forecast from a fixed list
- A schedule — code runs on a cron
- A queue message — code runs when a message arrives
- A blob or object created — code runs when a file lands

In the Azure portal that is one Function App with several functions underneath. HTTP sits under `/api/…`. Queue, timer, and blob triggers are siblings. Logs go to Application Insights.

In the AWS console each Lambda is its own resource. HTTP goes through API Gateway (an invoke URL, and no `/api` prefix in this demo). Queue, schedule, and S3 are separate functions, with CloudWatch logs on each.

Locally, Aspire orchestrated Azure Functions Core Tools, Lambda test tooling, and a small compare UI so both platforms could be hit side by side. OpenTelemetry in the Aspire dashboard is a useful way to explain distributed debugging before anyone is staring at two portals. SAM and CDK remain the usual AWS-native alternatives when you are not already in Terraform. Outside AWS-shaped CI, you still install a CLI and wire credentials yourself. Same friction I hit with [ECR](/posts/2026/acr-vs-ecr/).

## Problems that do not go away

Serverless removes server toil. It does not remove distributed-systems risk. On both clouds:

- **Cold starts.** .NET after idle is still a tax. On Lambda, smaller packages help, provisioned concurrency buys warmth, and SnapStart (from .NET 8) can resume from a snapshot if you recreate connections and anything unique after restore. On Functions, Consumption can chill, Premium always-ready instances trade money for predictability, and Flex Consumption sits between them. If the API must answer in tens of milliseconds on a quiet endpoint, budget for warm capacity.
- **Stateless discipline.** An in-memory session or cache is the wrong default unless you externalise it.
- **Timeouts.** Long work belongs in a queue, in chunks, or in a container.
- **Distributed debugging.** Gateway, function, and downstream service need correlation IDs. Otherwise you get two portals and no story.
- **Platform shape.** You adapt to triggers, limits, and packaging. You do not get a long-lived ASP.NET host on a box you fully control.

Azure-shaped friction I keep meeting: consumption-plan cold starts, VNet integration getting fiddly, and the cost of Premium once you decide always-ready is worth it.

AWS-shaped friction: more IaC per HTTP route, a handler string and CPU architecture that must match the zip you actually deployed, IAM (including PassRole in a sandbox), and JWT that has to make sense at the gateway and again inside the function.

Serverless is the wrong default when the load is steady, high, and predictable on one monolith. App Service, ECS, or an always-on container is often simpler and cheaper. Same for long-running workflows, heavy sustained CPU, or a large WebSocket fan-out. At work we use Lambda and ECS together. Serverless is one tool in the box.

For a chatty internal webhook that can tolerate a short pause, both are fine. For a public API with a tight latency SLO, measure before you commit.

## What I actually reach for

### Azure Functions when

- Many triggers should share one app's config, identity, and logs
- The team and the identity stack are Azure-native (Entra, APIM, managed identity)
- Bindings would cut boilerplate you would otherwise write
- Application Insights end to end is the path you already operate
- The app already sits next to Static Web Apps, Cosmos, Service Bus, or Key Vault
- You want Premium for VNet or predictable warm instances

### Lambda when

- You want fine-grained routes, per-function IAM, and a mix of public and VPC exposure
- Infrastructure is already AWS, and Terraform (or SAM/CDK) is how change ships
- The event sources are SQS, EventBridge, or S3, and API Gateway or a function URL is an acceptable front door
- CloudFront, WAF, and an HTTP API are the edge you actually want

### Either when

- The job is a thin webhook or a nightly timer
- You measure cold starts and cost instead of arguing from a blog post, including this one

The useful question is which operational model the team can understand, automate, and support for the work in front of them. Match the cloud you are already paying for, then optimise. Multi-cloud "just because" usually costs more in cognitive load than it saves in invoice line items. Same advice as ACR and ECR.

## What I would remember

1. We moved from owning servers to owning smaller units of code. Serverless trades machine ops for a platform contract. You still design for failure, security, and data.
2. Azure Functions and AWS Lambda solve the same class of problem with different packaging. An app host with bindings, or separate functions, roles, and API integrations in IaC. The portal demo makes that obvious in five minutes. The code looks similar. The deploy does not.
3. Cold starts, observability, and auth do not disappear. They need a decision, not a hope.

What have you shipped on Lambda or Functions lately, and which packaging annoyed you more? Tell me in the comments.

## Resources

- [Azure Functions documentation](https://learn.microsoft.com/en-us/azure/azure-functions/)
- [Azure Functions isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide)
- [Azure Functions hosting plans](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale)
- [Azure Functions pricing](https://azure.microsoft.com/en-gb/pricing/details/functions/)
- [AWS Lambda documentation](https://docs.aws.amazon.com/lambda/)
- [AWS Lambda pricing](https://aws.amazon.com/lambda/pricing/)
- [Working with API Gateway and Lambda](https://docs.aws.amazon.com/lambda/latest/dg/services-apigateway.html)
