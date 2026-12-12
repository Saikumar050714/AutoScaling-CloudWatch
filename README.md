# AWS EC2 Auto Scaling & CloudWatch Monitoring

A hands-on walkthrough demonstrating **AWS EC2 Auto Scaling** with **Target Tracking Scaling Policies** and **Amazon CloudWatch Alarms**, verified by generating synthetic CPU load with `stress-ng` on Amazon Linux 2023.

---

## Architecture & Configuration Summary

| Component | Name / Identifier | Key Details |
| :--- | :--- | :--- |
| **Region & AZs** | `us-east-1` | `us-east-1a`, `us-east-1b` |
| **Launch Template** | `MyTemplate` (`lt-0ac567bcece8a7808`) | AMI `ami-00be561c77abfcb70`, Instance Type `t3.micro`, Key Pair `KryForAutoScaling`, Security Group `sg-014358d444ed7ff75` |
| **Auto Scaling Group** | `MyASGroup` | Scaling limits: `1` (min) – `2` (max), Desired capacity: `2` |
| **Target Group** | `MyTG` | Target type: `Instance`, Protocol/Port: `HTTP: 80`, VPC: `vpc-01ba8127f2ad595f2` |
| **CloudWatch Alarms** | `TargetTracking-MyASGroup-AlarmHigh-...` & `AlarmLow-...` | Scale-out threshold: `CPUUtilization > 70` for 3 datapoints within 3 minutes |
| **Load Generator** | `stress-ng` (`0.15.05-1.amzn2023.x86_64`) | Used to drive CPU utilization above the 70% threshold |

---

## Process Walkthrough

### 1. Launch Template & Auto Scaling Group (`MyASGroup`)

An Auto Scaling group named **`MyASGroup`** was configured using the launch template **`MyTemplate`** (`lt-0ac567bcece8a7808`) with `t3.micro` instances and scaling limits set to a minimum of `1` and a maximum of `2` instances. After scaling out, desired capacity reached `2` (`At desired capacity`).

![Auto Scaling Group Configuration](./processClips/3.png)

---

### 2. Target Group Configuration (`MyTG`)

An EC2 Target Group named **`MyTG`** was created for instance targets over `HTTP: 80` (`HTTP1`, IPv4) in VPC `vpc-01ba8127f2ad595f2`, showing `2` registered targets (no load balancer associated at the time of capture).

![Target Group Details](./processClips/2.png)

---

### 3. Generating CPU Load with `stress-ng`

To test the scaling policy, `stress-ng` was installed on an Amazon Linux 2023 EC2 instance and executed to saturate the CPU. `top` output confirms `stress-ng-cpu` driving CPU usage up to `99.3%` (with load averages reaching `2.00, 1.32, 0.61`) before returning to idle (`99.8 id`) once the stress run completed.

```bash
# Example commands used to install stress-ng and inspect CPU load
sudo dnf install -y stress-ng
top
```

![CPU Stress Test Output in top](./processClips/4.png)

---

### 4. CloudWatch Target Tracking Alarm

The sustained CPU spike pushed `CPUUtilization` to a peak of **`74.1%`**, breaching the target tracking high alarm condition (`CPUUtilization > 70 for 3 datapoints within 3 minutes`) on **`TargetTracking-MyASGroup-AlarmHigh-09703471-b632-4428-b53c-a50336477c3b`**. The alarm briefly entered the **In alarm** state (shown in red on the timeline) to trigger scale-out, then returned to **OK** (green) once CPU usage subsided.

![CloudWatch Alarm CPUUtilization Graph](./processClips/5.png)

---

### 5. Scaled-Out EC2 Instances Verification

In the EC2 Instances console, **`MyASGroup`** launched and maintained **`2` running `t3.micro` instances** distributed across two Availability Zones (`us-east-1a` and `us-east-1b`), both passing `3/3` status checks:

- `i-07b164c0ee3de5497` — `Running` (`us-east-1b`, `3/3 checks passed`)
- `i-02fa64e4060941581` — `Running` (`us-east-1a`, `3/3 checks passed`)

![EC2 Instances Console](./processClips/1.png)

---

## Repository Contents

- [`README.md`](./README.md) — Project documentation and walkthrough
- [`processClips/`](./processClips) — Console and terminal screenshots (`1.png` – `5.png`) capturing the Auto Scaling and CloudWatch workflow
