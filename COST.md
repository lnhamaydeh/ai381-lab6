# COST.md · the churn service on AKS vs Azure Container Apps

Pay-as-you-go, Linux, East US, USD, 730 h/month (Azure Pricing Calculator, December 2026).

## AKS (same setup as minikube)
| Item | Choice | Per month |
|---|---|---|
| Cluster management | AKS Free tier | $0 |
| Nodes | 2 x Standard_D2s_v5 (2 vCPU, 8 GiB), ~$0.096/h | ~$140 |
| OS disks | 2 managed disks | ~$20 |
| Load balancer | Standard LB for the Gateway | ~$18 |
| Public IP | 1 static IP | ~$4 |
| Monitoring | Prometheus + Grafana inside the cluster | $0 extra |
| **Total** | | **~ $182** |

## Azure Container Apps, scaled to zero
| Usage | Per month |
|---|---|
| Class use (~2 h/day, 0.5 vCPU / 1 GiB): inside the free grant (180,000 vCPU-s, 360,000 GiB-s, 2 M requests) | ~ $0 |
| Always on, 1 replica 24/7 | ~ $35 |

## When each wins
Container Apps wins for one small model API with low or spiky traffic: it scales to zero and we run no cluster.
AKS wins when we run many services or need our own autoscaling, Gateway, GitOps and in-cluster monitoring, with steady traffic that keeps the nodes busy.
For this churn API alone, Container Apps is about 5x cheaper; AKS pays off only when we need the extra control.

# Lab 6 · LLM serving

| Run | Model | Hardware | Concurrency | TTFT median (s) | TTFT worst (s) | Tokens/s | $ per 1M tokens |
|---|---|---|---|---|---|---|---|
| Laptop | qwen3:4b-instruct | RTX 4050 6 GB (17% CPU / 83% GPU) | 1 | 0.04 | 0.05 | 23.6 | n/a |
| Laptop | qwen3:4b-instruct | RTX 4050 6 GB (17% CPU / 83% GPU) | 4 | 0.10 | 18.23 | 24.2 | n/a |
| Cloud size (Option B) | qwen2.5:3b | 2 vCPU, 4 GiB | 1 | 0.39 | 0.60 | 2.9 | 20.57 |
| Cloud size (Option B) | qwen2.5:3b | 2 vCPU, 4 GiB | 4 | 41.84 | 42.59 | 4.8 | 12.53 |

Price: Azure Container Apps, $0.216 per hour for 2 vCPU and 4 GiB while running.

- **Cold start:** with scale to zero we pay nothing while idle, but the first user waits. I measured 5.4 s until the server responded, and 8.5 s until the first answer after a restart. This does not include pulling the image, so a real cloud cold start can be longer. Running all month would cost about $158.
- **Laptop vs cloud size:** the laptop was about 8x faster (23.6 vs 2.9 tokens/s) because it uses a GPU. The models are also different, so this is not a pure hardware comparison.
- **Concurrency:** four requests lowered the cloud-size cost from $20.57 to $12.53 per 1M tokens, but the median wait rose from 0.39 s to 41.84 s, because the server handles two requests at a time.
- **Token usage:** 94% of the tokens through the gateway were input (44,386 vs 2,772 generated), because the documents and instructions are sent with every question.
