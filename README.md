# quantx-ai-hardware-quantization
QuantX helps AI hardware teams evaluate MXFP, BFP, NVFP, and custom quantization formats against real LLM and VLM workloads. Make data-driven numeric format decisions, accelerate validation, and reduce pre-silicon risk.
QuantX
Hardware-Aware Quantization Platform for AI Inference Silicon
Inference IP Architects · Numeric Format Exploration · Hardware Validation\
🚀 Request Evaluation · 🌐 Website · 📬 Contact

Overview
QuantX is a hardware-aware quantization platform built specifically for teams designing AI inference silicon.
Most quantization frameworks help machine learning engineers deploy models onto existing hardware. QuantX addresses a fundamentally different problem:
Which numeric format should be implemented in silicon before tape-out?QuantX enables architecture teams to evaluate custom numeric formats against production-scale Large Language Models (LLMs) and Vision Language Models (VLMs), measure accuracy degradation before hardware implementation, and establish a software golden reference for RTL and silicon validation.
Built by 10xEngineers for AI accelerator companies, RISC-V processor vendors, inference IP teams, and custom AI hardware startups.

:zap: At a Glance
Target UsersAI Inference IP ArchitectsPrimary Use CaseNumeric Format Design-Space ExplorationModel Range1B – 14B ParametersSupported FormatsMXFP · BFP · NVFP · AMXFP · FP16+INTOptimization EngineAutomated Multi-Level Bit AllocationValidation FlowGolden Reference for RTL & SiliconDeploymentExisting SDK Integration or Custom SDK DevelopmentRoadmap Growth~1 New Model Added Per Month
:arrows_counterclockwise: Workflow Diagram
Traditional Hardware Design Flow
┌────────────────────────────────────────────────────────────┐
│                    TRADITIONAL WORKFLOW                    │
│                                                            │
│ Numeric Format Choice                                      │
│          │                                                 │
│          ▼                                                 │
│ RTL Development                                            │
│          │                                                 │
│          ▼                                                 │
│ Verification                                               │
│          │                                                 │
│          ▼                                                 │
│ Tape-Out                                                   │
│          │                                                 │
│          ▼                                                 │
│ Run Real LLMs/VLMs                                         │
│          │                                                 │
│          ▼                                                 │
│ Discover Accuracy Loss                                     │
│                                                            │
│ ❌ Too Late To Change Numeric Format                        │
└────────────────────────────────────────────────────────────┘QuantX Workflow
┌────────────────────────────────────────────────────────────┐
│                       QUANTX FLOW                          │
│                                                            │
│ Select Numeric Format                                      │
│          │                                                 │
│          ▼                                                 │
│ QuantX Simulation                                           │
│          │                                                 │
│          ▼                                                 │
│ Run Real LLMs & VLMs                                       │
│          │                                                 │
│          ▼                                                 │
│ Evaluate Accuracy / Memory / Compression                   │
│          │                                                 │
│          ▼                                                 │
│ Compare Candidate Formats                                  │
│          │                                                 │
│          ▼                                                 │
│ Make Silicon Decision With Data                            │
│                                                            │
│ ✅ Before RTL Freeze                                        │
└────────────────────────────────────────────────────────────┘

:building_construction: QuantX Architecture
┌──────────────────────────────────────────────────────────────┐
│                        QUANTX PIPELINE                       │
│                                                              │
│  HuggingFace Models                                          │
│          │                                                    │
│          ▼                                                    │
│  Calibration Dataset                                          │
│          │                                                    │
│          ▼                                                    │
│  Meta Optimization Engine                                     │
│          │                                                    │
│          ▼                                                    │
│  Feature Selection                                            │
│          │                                                    │
│          ▼                                                    │
│  Quantization Engine                                          │
│     RTN / GPTQ / GPTAQ                                        │
│          │                                                    │
│          ▼                                                    │
│  Evaluation Layer                                             │
│   LM-Eval / LMMS-Eval                                         │
│          │                                                    │
│          ▼                                                    │
│  Benchmark & Validation Reports                               │
└──────────────────────────────────────────────────────────────┘

:dart: Core Workflows
:mag: Design-Space Exploration
Evaluate numeric formats before hardware implementation.

MXFP exploration
BFP exploration
NVFP exploration
AMXFP exploration
Proprietary custom formats
Accuracy vs memory tradeoff analysis
Pareto frontier generation


:test_tube: Hardware Validation
Use QuantX as a software golden reference model.

RTL verification
Datapath validation
Silicon bring-up
Numerical accuracy closure
Regression testing
When RTL output diverges from QuantX output, engineers immediately know where to investigate.

:rocket: SDK Deployment
Deploy QuantX-compressed models into production environments.

Existing inference SDK integration
Custom runtime development
Compiler stack integration
Hardware-specific deployment optimization


:jigsaw: Numeric Format Support
FormatDescriptionFP16 + INTFP scaling with integer elementsMXFPOCP Microscaling FormatBFPBlock Floating PointNVFPFP8 scale with FP4 elementsAMXFPDual-scale Microscaling Format
Additional formats can be added through QuantX's modular architecture.

:triangular_ruler: Quantization Features
Rounding Methods

RTN (Round-to-Nearest)
GPTQ
GPTAQ
Outlier Reduction

Scaling
Clipping
Rotation
Reordering
Structural Optimization

Mixed Precision
Tensor Granularity Control
Per-Channel Quantization
Per-Group Quantization
CodeBook Quantization


:brain: Meta-Optimization Engine
The QuantX Meta-Optimization Engine automates what traditionally requires weeks of manual experimentation.
Level 1 — Transformer Block Allocation
Scores transformer blocks based on:

Cosine similarity
Token similarity
Span score
Z-score analysis
Domain expertise priors
High-importance blocks receive more precision.

Level 2 — Tensor-Level Refinement
Independent scoring of:

Query projections
Key projections
Value projections
Output projections
FFN Up
FFN Gate
FFN Down


Level 3 — Format-Aware Feature Selection
Automatically activates compatible algorithms depending on:

Numeric format
Model architecture
Memory constraints
Hardware limitations


:robot_face: Supported Models
Language Models
Llama Family

Llama 2
Llama 3.1
Llama 3.2
Qwen Family

Qwen 2
Qwen 2.5
Qwen 3


Vision Language Models

Qwen 3 VL
Llava-Next 1.6 7B
SmolVLM
SmolVLM2


Generative & Legacy Models

CLIP
OPT
Stable Diffusion 1.5
Stable Diffusion 3.5
Stable Diffusion XL


:bar_chart: Benchmark Highlights
ModelFormatResultLlama 3.2 1BINT + FP58% accuracy-gap recovery vs RTNLlama 3.1 8BBFPSurpasses baseline GSM8K scoreQwen 3 VL 2BINT + FP54% accuracy-gap recoveryQwen 2.5 VL 7BBFPNear-baseline ChartQA accuracy
Across all evaluated configurations, QuantX consistently outperforms vanilla RTN quantization.

:gear: QuantX + Baltoro
QuantX integrates directly with Baltoro, 10xEngineers' AI compiler stack.
Pretrained Model
       │
       ▼
    QuantX
       │
       ▼
Compressed Model
       │
       ▼
    Baltoro
       │
       ▼
Optimized Machine Code
       │
       ▼
Custom AI HardwareTogether they provide a complete path from model compression to deployment on custom silicon.

:bulb: Why QuantX?
Traditional ChallengeQuantX SolutionNumeric format selected using intuitionData-driven format explorationAccuracy validated after hardware existsAccuracy validated before tape-outWeeks of manual quantization sweepsAutomated optimization engineNo software golden referenceHardware validation workflowLimited support for custom formatsNative MXFP, BFP, NVFP, AMXFP support
:rocket: Getting Started

Schedule a technical discussion with the QuantX team
Share your target hardware architecture
Define candidate numeric formats
Run QuantX exploration on representative workloads
Review accuracy, memory, and implementation tradeoffs
Select the optimal format before silicon commitment


:mailbox_with_mail: Contact & Access
Websitehttps://10xengineers.aiRequest Evaluationhttps://10xengineers.ai/contact-usEmailcontact@10xengineers.aiLocationSan Diego, CA, USALinkedInhttps://linkedin.com/company/10x-engineersYouTubehttps://youtube.com/@10xengineers
:link: Related Products
ProductDescriptionBaltoroMLIR-based AI compiler stackCompiler & Toolchain ServicesCustom compiler developmentAI Infrastructure SoftwareEnd-to-end inference softwareRISC-V AI SolutionsHardware-software co-design services
Copyright © 2025 10xEngineers · All Rights Reserved
