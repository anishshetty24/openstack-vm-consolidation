# Energy-Efficient VM Consolidation using OpenStack

Academic team project by **Anish Shetty, Shashank Sawkar, Sumit Rathod, and Harsha Hosamani**, KLE Technological University, under **Prof. Nagratna Kulenavar** (2025–2026).

Predict compute-host workload using a Gated Recurrent Unit (GRU), then use Integer Linear Programming (ILP) to plan VM placement on fewer active hosts while respecting resource capacity and migration cost.

## Status and source

This repository documents the supplied **Cloud_Report_Final.pdf**. It currently contains report-based project documentation; the report PDF and extracted figures are pending upload. Complete original source code, trained weights, and raw experimental data were not supplied. This is not an executable or independently reproduced implementation.

**Requested deployment target: OpenStack Yoga.** The report identifies OpenStack but does not name its release or provide release-specific installation commands. Yoga is the repository owner's requested target, not a verified fact from the report.

## Architecture and workflow

The data plane contains physical hosts, hypervisors, and VMs. The control plane monitors resource usage, predicts workload, and plans consolidation.

1. Collect timestamped CPU, memory, disk I/O, network traffic, system load, VM count, and latency observations for each compute host.
2. Normalize historical observations and form fixed-length sequences.
3. Predict future CPU utilization using a GRU model.
4. Identify underutilized and overloaded hosts and solve the ILP placement problem.
5. Review proposed moves and evaluate utilization and estimated energy before and after consolidation.

## Experimental environment described in the report

| Component | Report specification |
| --- | --- |
| Operating system | Ubuntu 22.04 LTS in experimental setup |
| Cloud | Private OpenStack; central controller and multiple uniform-capacity compute nodes |
| Hypervisor | QEMU/KVM |
| Hardware requirements | Multi-core x86, at least 8 GB RAM, at least 50 GB disk, stable local network |
| Instance configuration | 1 vCPU, 1 GB RAM, 20 GB storage |
| Prediction | Python, TensorFlow/Keras, NumPy, Pandas, scikit-learn |
| Optimization | PuLP; CBC shown in the code screenshot |
| Monitoring | psutil and OpenStack CLI/API in Table 5.1 |

## GRU workload prediction

Figure 4.4 shows a per-host MinMaxScaler, an 80/20 chronological sequence split, a **32-unit GRU** followed by **Dense(1)**, Adam with MSE, **30 epochs**, and **batch size 16**. The final sequence predicts CPU utilization, which is inverse-transformed and clipped to 0–100 percent.

The screenshot omits feature definitions, sequence length, sequence-construction function, imports, and input loading. It fits the scaler before splitting, so a reproduction should assess preprocessing leakage. It is partial code evidence, not a complete training program.

## ILP consolidation planning

Minimize **sum(y[j]) + alpha × sum(z[i])**, where y[j] indicates an active host and z[i] indicates a migrated VM. Binary x[i,j] indicates placement of VM i on host j.

- Assign each VM to exactly one host: sum_j x[i,j] = 1.
- Require an active destination: x[i,j] ≤ y[j].
- Respect capacity: sum_i x[i,j] × R[i] ≤ C[j].
- Mark a VM as migrated if its selected host differs from its current host.

The text discusses CPU and memory constraints. Figure 4.5 shows one resource vector R and capacity vector C. The supplied material does not completely define inventories, capacities, alpha, or the conversion of host forecasts into per-VM demands.

## OpenStack Yoga setup checklist

The following sequence is grounded in the report. It is **not a complete Yoga installer**, and no cloud infrastructure was deployed while preparing this repository.

1. Prepare controller and compute machines with stable local connectivity.
2. Establish the private OpenStack environment and register compute nodes. The report allows DevStack or a multi-node setup without supplying commands.
3. Verify compute-node and hypervisor visibility as illustrated in Figure 4.1.
4. Provision experimental instances using the configuration above.
5. Collect timestamped metrics per hostname and retain CSV observations.
6. Prepare the Python prediction and optimization libraries from Table 5.1.
7. Train and evaluate the GRU on historical and unseen observations.
8. Generate and review a capacity-constrained ILP plan.
9. Evaluate before/after utilization and model-based energy, documenting the migration mechanism actually used.

A reproducible Yoga installation still requires compatible OS/package/installer versions, node addresses and interfaces, tenant/provider networking, service configuration, image source, storage layout, installation commands, and migration preconditions. These details are absent from the report and must come from the original lab configuration or a separate installation reference.

## Reported results and limitations

Section 5.5 reports approximately **20–25% power savings** and lower/smoother CPU utilization after consolidation. Section 1.4.2 specifies **model-based energy estimation rather than hardware power measurements**. These are report claims, not benchmarks reproduced by this repository.

The abstract mentions evacuation, section 4.5 mentions cold migration, and section 4.6 leaves direct migration and power-management API integration to future work. This repository does not claim tested automatic live migration or host shutdown. Monitoring prose mentions Sysbench while Table 5.1 lists psutil and OpenStack CLI/API; original collection scripts are absent.

## Evidence map

| Topic | Report reference |
| --- | --- |
| Authors and guide | Title page |
| Energy evaluation scope | Section 1.4.2 |
| Hardware/software | Sections 2.4 and 5.1 |
| Architecture and optimization equations | Chapter 3 |
| GRU and ILP partial implementations | Figures 4.4–4.5 |
| Migration limitations | Abstract and Sections 4.5–4.6 |
| Estimated power savings | Section 5.5 |
| Future work | Chapter 6 |

Future work described in the report includes additional workload features, longer observations, LSTM or reinforcement-learning approaches, live-migration integration, heterogeneous clouds, containers, and larger-scale evaluation.
