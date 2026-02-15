# Mini Proposal: Cloud-Edge Speculative Decoding Benchmark in Ianvs

**Applicant**: Nidhi Walke  
**Project**: Benchmarking Speculative Decoding for Cloud-Edge LLM Inference  
**Organization**: KubeEdge SIG AI / Ianvs

---

## 1. Problem Statement (Understanding)

### Why speculative decoding speedups aren't guaranteed in cloud-edge setups

I've been reading about speculative decoding and it seems really promising - the idea is simple: use a small, fast model to guess several tokens ahead, then have a bigger model verify them all at once. When both models run on the same machine, this can give you 2-3x faster generation. 

But when you split this across cloud and edge (small model on edge device, big model in cloud), the speedup often disappears or even makes things worse. Because:

**The network gets in the way**: Every time the edge model generates some draft tokens, they need to travel to the cloud for verification. Then the results travel back. This round-trip takes time - sometimes a lot of time. If your network has 100ms latency, you're waiting 100ms just for data to go back and forth, regardless of how fast your models are. When this network delay is bigger than the time you saved by doing parallel verification, you've actually lost performance.

**Acceptance rates vary a lot**: Speculative decoding only works well when the big model accepts most of the draft tokens. In cloud-edge setups, the edge model is usually much weaker (because edge devices have limited resources), so the quality gap is bigger. If the cloud model only accepts 2 out of 8 draft tokens, you just wasted network bandwidth sending 6 useless tokens. More rejected tokens = more network trips = worse performance.

**Cloud queuing adds uncertainty**: The cloud isn't sitting idle waiting for your requests. When your edge device sends draft tokens for verification, they might wait in a queue behind other requests. This waiting time is unpredictable and can easily add 50-100ms+ of delay. Meanwhile, your edge device is just sitting there doing nothing, which is wasteful.

### How network and hardware differences affect the actual speedup

What actually matters when you're running this across cloud and edge:

**Network latency (RTT) is critical**:
- If your round-trip time is under 20ms, speculative decoding can still work pretty well. You might get 1.5-2x speedup.
- Between 20-100ms, things get tricky. You need high acceptance rates to make it worthwhile.
- Above 100ms, you really need almost all draft tokens to be accepted, or you're better off just using the cloud model directly.
- The key point: when the time waiting for network is longer than the time saved by parallel processing, you lose.

**Bandwidth matters for large contexts**:
- Sending a few tokens is cheap - maybe a few kilobytes.
- But if you need to send the KV-cache (the model's "memory" of the conversation), that can be 50-100MB for a long chat.
- On a slow connection (say 10 Mbps), this could take several seconds.
- This is especially bad for long conversations where the context keeps growing.

**The model size ratio affects everything**:
Think about it this way - if your edge model is too small, it generates poor-quality drafts and the cloud rejects most of them. If it's too large, it's slow and defeats the purpose of having a fast draft model.

The sweet spot depends on your network:
- Good network (low latency): You can use smaller, faster edge models even if acceptance rate is only 50-60%
- Bad network (high latency): You need a bigger edge model that gives 80%+ acceptance rate to justify the network cost

**Real-world example**:
Let's say you're generating 200 tokens:
- Regular cloud-only: 200 tokens × 50ms per token = 10 seconds
- Speculative with 50ms RTT and 60% acceptance: You propose 8 tokens, 5 get accepted. So 200/5 = 40 round-trips × 50ms = 2 seconds + computation time ≈ 3-4 seconds total. That's better!
- Speculative with 150ms RTT and 60% acceptance: 40 round-trips × 150ms = 6 seconds + computation ≈ 7-8 seconds. Now it's worse than just using the cloud!

This is why we need a benchmark - to figure out when it actually helps and when it doesn't.

---

## 2. Benchmark Scope (What to evaluate)

The benchmark needs to test different conditions to understand when speculative decoding helps and when it doesn't. Here are the main things I think we should vary:

### Variable 1: Network conditions
This is probably the most important factor.

**Round-trip latency (RTT)**:
- Test values: 5ms, 20ms, 50ms, 100ms, 200ms
- Why these: 5ms is like same datacenter, 20ms is typical regional cloud, 100ms+ is cross-continent
- What we'll learn: At what point does latency kill the speedup?

**Bandwidth**:
- Test values: 10 Mbps, 50 Mbps, 100 Mbps, 1 Gbps
- Why these: 10 Mbps is a constrained edge connection, 1 Gbps is typical datacenter
- What we'll learn: Does bandwidth become a bottleneck for large contexts?

**Network stability (jitter)**:
- Test values: Stable (no variance), ±10ms variance, ±50ms variance
- Why this: Real networks aren't perfectly stable, we should test realistic conditions
- What we'll learn: How robust is speculative decoding to network instability?

### Variable 2: Model sizes and K value
These affect both quality and speed.

**Draft model size**:
- Options: 125M, 350M, 1.3B parameters
- Why: Smaller is faster but lower quality, larger is slower but better quality

**Verify model size**:
- Options: 7B, 13B parameters
- Why: These are common model sizes for production use

**Draft size K** (how many tokens to generate ahead):
- Test values: 2, 4, 8, 16, 32 tokens
- Why: Small K = less network overhead but less parallelism. Large K = more parallelism but more wasted tokens if rejected
- What we'll learn: What's the optimal K for different network conditions?

### Variable 3: Workload patterns

**Prompt length**:
- Test values: 128, 512, 1024, 2048 tokens
- Why: Longer prompts mean bigger KV-cache to sync

**Generation length**:
- Test values: 50, 200, 500 tokens
- Why: Short generations (chatbot) vs long generations (story writing)

**Concurrent requests**:
- Test values: 1, 5, 10, 20 requests at once
- Why: Tests cloud queuing behavior and edge parallelism

---

## 3. Metrics & Methodology (How to measure)

Here are the key metrics I plan to track and how I'll measure them properly:

### Main Metric 1: Time To First Token (TTFT)

**What it is**: How long you wait from hitting "send" until you see the first word appear.

**Why it matters**: This is what users actually feel. Nobody likes staring at a loading spinner.

**How I'll measure it**:
```
Start timer: When the request enters the edge device
Stop timer: When the first generated token comes back
```

This includes:
- Edge model processing the prompt
- Edge generating first draft tokens  
- Sending drafts to cloud (network time)
- Cloud verifying and generating first real token
- Sending result back (network time again)

I won't include warmup time (loading models into memory) because that's a one-time cost.

**Reporting**: I'll run at least 100 requests and report the average, median (p50), and p95 values. P95 is important because it tells you "95% of users will see this speed or better."

### Main Metric 2: Throughput (tokens per second)

**What it is**: Once generation starts, how many tokens per second are we producing?

**Why it matters**: This tells you if the system is efficient for long generations.

**How I'll measure it**:
```
Start timer: After the first token is generated
Stop timer: When we hit the end-of-sequence token
Throughput = (total_tokens_generated) / (time_elapsed)
```

For example: If we generate 200 tokens in 10 seconds, that's 20 tokens/second.

This includes all the network round-trips and everything, so it's a real measure of end-to-end efficiency.

**Reporting**: Average, p50, and p95 across many requests.

### Main Metric 3: End-to-end latency

**What it is**: Total time from request start to complete response.

**Simple formula**: `E2E = TTFT + (remaining_tokens / throughput)`

This is just combining the previous two metrics to get the full picture.

### Secondary Metric 4: Acceptance rate

**What it is**: Out of all the tokens the edge model proposes, what percentage does the cloud model accept?

**Why it matters**: This directly shows if the draft model is good enough. Low acceptance rate = wasted network bandwidth.

**Calculation**: `accepted_tokens / total_proposed_tokens × 100%`

For example: Edge proposes 8 tokens, cloud accepts 5 → 62.5% acceptance rate.

### Secondary Metric 5: Network overhead

**What it is**: What percentage of time are we just waiting for the network vs actually computing?

**Why it matters**: Helps identify if network is the bottleneck.

**Calculation**: `network_time / (network_time + compute_time) × 100%`

### How I'll ensure reproducibility

**Fixed randomness**: Set random seed to 42 for everything. This means if you run the same test twice, you get the same results.

**Fixed prompts**: I'll create a dataset of test prompts ahead of time. No random generation during tests.

**Warmup handling**: Before measuring anything, I'll run 5 "throwaway" inference cycles to warm up the models. Those don't count in the metrics.

**Network simulation**: I'll use Linux `tc` (traffic control) to artificially add latency and limit bandwidth. This is more reliable than testing on real networks which can vary.

**Multiple runs**: Each configuration gets tested at least 100 times, and I'll run the whole test suite 3 times independently to make sure results are stable.

---

## 4. High-level Design (How to land in Ianvs)

Looking at the Ianvs architecture diagram you shared, here's how I plan to fit this benchmark into the framework:

### Mapping to Ianvs components

**Test Environment Manager**:
This is where we configure what we're testing. For this benchmark:
- **Dataset**: Collection of test prompts (I'll create a mix of different lengths and types)
- **Pre-processing**: Tokenizing the prompts
- **Metrics**: The TTFT, throughput, and acceptance rate calculators
- **System setup**: Network constraints (RTT, bandwidth), model configurations

**Test Case Controller**:
This is the main execution engine. I'll need to add:
- **New paradigm template**: "Edge-Cloud Joint Inference with Speculative Decoding"
- **Simulation controller**: Run edge and cloud as separate processes (simulating real deployment)
- **Network simulator**: Inject latency and bandwidth limits between the two processes

**Story Manager**:
This generates the results. It will:
- Create comparison tables (baseline vs speculative decoding)
- Generate performance charts (RTT vs throughput, etc.)
- Build a leaderboard showing which configurations work best

### How the simulation will work

I'll run everything on a single machine but with two separate processes:

```
Process 1 (Edge):                    Process 2 (Cloud):
- Runs draft model (small)           - Runs verify model (large)
- Generates K draft tokens           - Verifies draft tokens
- Sends tokens →                     ← Sends acceptance result
  [Network Simulator adds delay]
```

The network simulator sits between them and adds realistic delays:
- RTT simulation: Makes each message wait X milliseconds
- Bandwidth limit: Throttles how much data can go through
- Jitter: Adds random variance to delays

This simulates real cloud-edge deployment without needing actual distributed hardware.

### Making it reproducible

**Pinned versions**:
- Models: I'll use specific HuggingFace commits (not just "latest")
- For example: `meta-llama/Llama-2-7b-hf@a83f7f6c7b7` instead of just the model name
- Libraries: Lock all Python packages to exact versions

**Fixed seeds**:
- Set `random.seed(42)` everywhere
- This means token sampling is deterministic - same input = same output

**Pre-generated prompts**:
- Create prompt dataset ahead of time with checksum
- No generating prompts on the fly during tests

**Docker containers**:
- Everything runs in containers with fixed base images
- Makes it easy for others to reproduce exactly

### Configuration file structure

Here's a simplified version of what the config will look like:

```yaml
benchmark:
  name: "cloud-edge-speculative-decoding"
  
dataset:
  prompts_file: "data/test_prompts.json"
  num_samples: 100
  
models:
  draft:
    name: "facebook/opt-125m"
    device: "edge"
    quantization: "fp16"
  
  verify:
    name: "meta-llama/Llama-2-7b-hf" 
    device: "cloud"
    quantization: "fp16"

speculative_decoding:
  draft_size_k: [4, 8, 16]  # Test these K values
  temperature: 0.0  # Greedy decoding for reproducibility
  max_tokens: 200

network:
  rtt_ms: [5, 20, 50, 100, 200]  # Test these latencies
  bandwidth_mbps: [10, 50, 100, 1000]  # Test these bandwidths
  
metrics:
  - ttft  # Time to first token
  - throughput  # Tokens per second
  - acceptance_rate  # Draft acceptance %

baselines:
  - name: "cloud_only"  # Just use cloud model, no speculation
  - name: "edge_only"   # Just use edge model, no cloud
```

### File structure in Ianvs

```
ianvs/
├── testcases/
│   └── speculative_decoding/
│       ├── config.yaml              # Main configuration
│       ├── algorithms/
│       │   ├── baseline_decoder.py  # Regular decoding
│       │   └── speculative_decoder.py  # Our implementation
│       ├── data/
│       │   └── test_prompts.json    # Test dataset
│       └── metrics/
│           └── metrics.py           # TTFT, throughput, etc.
│
└── core/
    └── testcasecontroller/
        └── edge_cloud_simulator/
            ├── edge_process.py      # Runs draft model
            ├── cloud_process.py     # Runs verify model  
            └── network_sim.py       # Adds delays
```

This structure follows Ianvs patterns and makes it easy to extend later.

---

## 5. Milestones (9-12 Weeks Plan)

Here's my realistic timeline for completing this project:

### Weeks 1-3: Get the basics working

**What I'll build**:
- Set up my development environment (Docker, Ianvs, models)
- Implement basic speculative decoding on a single machine (no network simulation yet)
- Create a test dataset with 100+ diverse prompts
- Build the metrics tracking system (TTFT, throughput, acceptance rate)

**How I'll know I'm done**:
- Baseline autoregressive decoding works and gives consistent results
- Single-host speculative decoding shows at least 1.5x speedup
- I can run the same test 3 times and get nearly identical numbers (under 5% variance)
- Results are saved to CSV/JSON files correctly

**Deliverable**: A working baseline that I can build on, plus documentation showing it works.

---

### Weeks 4-6: Add network simulation and split edge/cloud

**What I'll build**:
- Network simulator using Linux `tc` to add latency and bandwidth limits
- Split the code so draft model runs in one process and verify model in another
- Communication layer between the two processes (probably using gRPC)
- Run first real cloud-edge tests

**What I'll test**:
- 3 different latencies (20ms, 50ms, 100ms)
- 3 different K values (4, 8, 16 draft tokens)
- Compare against both baselines (cloud-only and single-host speculative)

**How I'll know I'm done**:
- Network simulator adds exactly the delays I configure (verified with ping tests)
- Edge and cloud processes talk to each other successfully
- At least one configuration beats the cloud-only baseline
- I can generate a report showing performance vs RTT

**Deliverable**: Working cloud-edge simulation with initial benchmark results.

---

### Weeks 7-9: Full benchmark suite and Ianvs integration

**What I'll build**:
- Test all combinations: 5 RTT levels × 4 bandwidth levels × 5 K values = 100+ configurations
- Try multiple model pairs (different sizes)
- Test concurrent requests (what happens with 10 requests at once?)
- Integrate everything properly into Ianvs framework
- Add p50/p95/p99 percentile tracking

**How I'll know I'm done**:
- Full benchmark runs without crashing (this will take hours)
- Results are reproducible (run it 3 times, get same patterns)
- Can run the benchmark using Ianvs command: `ianvs -f testenv.yaml`
- Generated leaderboard shows which configurations perform best
- Detailed report with charts and comparisons

**Deliverable**: Complete benchmark suite integrated into Ianvs, with comprehensive results.

---

### Weeks 10-12: Add my innovation and wrap up

**What I'll build**:
- Implement adaptive batch speculation (explained in section 6)
- Compare it against fixed-K speculative decoding
- Write complete documentation (README, setup guide, troubleshooting)
- Create example configs for different scenarios
- Write a blog post or technical article about findings

**How I'll know I'm done**:
- Adaptive method shows improvement in at least 2 network conditions
- Code is clean, documented, and ready for PR to Ianvs repo
- Someone else can follow my docs and run the benchmark
- Final report is published
- Maintainers approve it's ready to merge

**Deliverable**: Complete project with innovative feature, ready for production use.

---

## 6. Innovative Acceleration Idea

### My idea: Adaptive Draft Sizing with Smart Batching

After thinking about the cloud-edge problem, I realized that using a fixed K (number of draft tokens) doesn't make sense. Why? Because network conditions vary, and acceptance rates vary. What works well on a fast network might be terrible on a slow one.

So here's my innovation: **Let the system automatically adjust K based on what's actually happening.**

---

### How it works (the mechanism)

**Standard speculative decoding** does this:
1. Edge generates K=8 tokens (always 8, no matter what)
2. Send them to cloud
3. Cloud verifies, accepts some number
4. Repeat

The problem: If your network is slow, K=8 might not be enough to justify the wait. If your network is fast and acceptance is low, K=8 is wasting bandwidth.

**My adaptive approach**:
1. Start with K=8 (reasonable default)
2. After each round, look at:
   - How many tokens were accepted?
   - How long did the network take?
   - Are we being efficient?
3. Adjust K for next round:
   - High latency + good acceptance → increase K (make fewer network trips)
   - Low latency + poor acceptance → decrease K (don't waste bandwidth)
   - Everything in between → adjust gradually

**Plus: Smart batching**
When network latency is really high (like 100ms+), I'll generate draft tokens for multiple rounds at once and send them together. This reduces the number of network round-trips.

For example:
- Instead of: Generate 8 tokens, wait 100ms, generate 8 more, wait 100ms...
- Do this: Generate 16 tokens (for 2 rounds), send together, wait 100ms once

**Plus: Smarter KV-cache handling**
Instead of sending the entire model memory (KV-cache) every time, just send the changes. This saves a ton of bandwidth, especially for long conversations.

---

### Why this helps in cloud-edge scenarios

**Problem 1: High latency kills performance**

Without adaptation:
- RTT = 100ms, K=8, acceptance=60%
- Need 200 tokens total
- That's 200/(8×0.6) ≈ 42 network trips
- Total network wait: 42 × 100ms = 4.2 seconds

With my adaptive approach:
- System sees high RTT, increases K to 16
- With batching, effectively K=32 per network trip
- That's 200/(32×0.6) ≈ 11 network trips  
- Total network wait: 11 × 100ms = 1.1 seconds
- **Almost 4x better!**

**Problem 2: Bandwidth is limited**

The KV-cache (model's memory) for a 1024-token conversation is about 80MB. Sending this every round on a 10 Mbps connection takes 64 seconds - that's insane!

My incremental sync approach:
- Only send what changed: ~200KB instead of 80MB
- On 10 Mbps: 0.16 seconds instead of 64 seconds
- **400x bandwidth savings**

**Problem 3: Cloud queuing adds delays**

When the cloud is busy, requests wait in a queue. By batching multiple speculation rounds into one request:
- Fewer total requests → less queue waiting
- Each request does more work → better cloud GPU utilization
- System self-throttles when cloud is overloaded (by reducing K)

---

### Trade-offs and risks

**Risk 1: Larger K might mean lower acceptance**

If we generate 32 tokens ahead instead of 8, the model might be less confident about tokens 25-32, leading to lower acceptance rates.

*My mitigation*: Only increase K when recent acceptance rate is good (>70%). If acceptance drops below 50%, quickly reduce K back down.

**Risk 2: More compute on the edge device**

Generating more draft tokens uses more edge compute. If the edge device is already maxed out, this could backfire.

*My mitigation*: Monitor edge CPU/GPU usage. Only enable batching when there's spare capacity. Set a MAX_K based on edge device capabilities.

**Risk 3: Harder to debug**

When K keeps changing, it's harder to reproduce issues and understand what's happening.

*My mitigation*: Log every K adjustment with the reasoning. Provide a "fixed-K mode" for debugging. Extensive unit tests to ensure adjustment logic is sound.

---

### How I'll test this

I'll compare three approaches:

**Baseline 1**: Regular cloud-only inference (no speculation)
**Baseline 2**: Fixed-K speculative decoding (K=8, never changes)
**My approach**: Adaptive K with batching

**Test variables**:
- RTT: 10ms, 50ms, 100ms, 200ms
- Bandwidth: 10 Mbps, 50 Mbps, 100 Mbps
- Model acceptance rates: 40%, 60%, 80% (by using different model pairs)
- Concurrent requests: 1, 5, 10

**What I expect to find**:

| Network Condition | Winner | Why |
|---|---|---|
| Low latency (<20ms) | Probably tie between fixed and adaptive | Not much to optimize |
| Medium latency (50ms) | Adaptive wins by ~1.5x | Adjusts K to reduce trips |
| High latency (>100ms) | Adaptive wins by ~2-3x | Batching really helps |
| Low bandwidth | Adaptive wins | KV-cache savings matter |
| Variable/unstable network | Adaptive wins | Adapts to conditions |

**Metrics I'll track**:
- All the standard ones (TTFT, throughput, latency)
- Plus: Average K used, how often K was adjusted, network efficiency
- Speedup ratio: `my_method_throughput / baseline_throughput`

---

### What Ianvs config changes are needed

To benchmark my adaptive approach, I'll need to add these config options:

```yaml
speculative_config:
  # Existing
  draft_size_k: 8
  
  # New for adaptive mode
  adaptive_enabled: true  # Turn on adaptive K
  k_min: 4
  k_max: 32
  k_adjust_every_n_cycles: 10  # Don't adjust too frequently
  
  # New for batching  
  batching_enabled: true
  batch_when_rtt_above_ms: 50  # Only batch on slow networks
  max_batch_depth: 3  # Don't batch more than 3 cycles
  
  # New for KV-cache
  kv_cache_mode: "incremental"  # vs "full"
```

And I'll log these extra metrics:
```json
{
  "cycle_id": 42,
  "k_used": 12,
  "k_adjustment_reason": "high_rtt_good_acceptance",
  "was_batched": true,
  "batch_size": 2,
  "kv_cache_bytes_sent": 204800,
  "acceptance_rate": 0.73
}
```

This way, we can see exactly what the adaptive system is doing and whether it's making good decisions.

---

## Conclusion

I'm really excited about this project. LLM inference at the edge is becoming super important - think about running AI on phones, IoT devices, or edge servers - but making it fast is hard when you have to deal with slow networks and limited hardware.

Speculative decoding is a clever idea that can help, but nobody really knows when it works and when it doesn't in cloud-edge scenarios. That's the gap this benchmark will fill.

What I like most about this project:
- **Practical impact**: The benchmark will help real developers make informed decisions about deployment
- **Learning opportunity**: I'll get hands-on experience with LLM inference, distributed systems, and benchmarking
- **Room for innovation**: The adaptive K idea could actually make a difference in production systems
- **Open source contribution**: This will be useful to the KubeEdge community and beyond

I've laid out a realistic 12-week plan that starts with the basics and builds up to the complete solution. I'm confident I can deliver this, and I'm looking forward to working with the Ianvs maintainers to make it happen.

Thanks for considering my application!

---

**Contact**: [nidhiwalke26@gmail.com]  
**GitHub**: [https://github.com/26nidhi]  
**Date**: February 15, 2026
