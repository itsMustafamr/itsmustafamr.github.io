---
layout: archive
#   
permalink: /cv/
author_profile: false
redirect_from:
  - /resume
---

<div class="cv-main-container">
  <div class="cv-header">
    <div class="cv-title">
      <h1>CV</h1>
      <p>This is the curriculum vitae of {{ site.author.name }}.</p>
    </div>
    <div class="cv-pdf">
      <a href="https://drive.google.com/file/d/1NSafYfmzddpe32ft9-ZsD5zoZeAHjO4B/view?usp=sharing" class="btn btn--inverse" target="_blank" aria-label="Download PDF">
        <i class="fa-solid fa-file-arrow-down"></i>
      </a>
    </div>
  </div>

  <div class="cv-section-card">
    <h2>General Information</h2>
    <ul style="list-style-type: none; padding-left: 0;">
      <!-- <li><strong>Full Name:</strong>Mohammed Musthafa Rafi</li>
      <li><strong>Email:</strong> mohd7@iastate.edu</li> -->
      <!-- <li><strong>Address</strong> 1111 Woi Rd. 0035A Roy J Carver Colab, Ames, IA 50014</li> -->
      <!-- <li><strong>Address:</strong> ISU Laboratory of Mechanics 2519 Union Dr, Ames, IA 50011</li> -->
      <!-- <li><strong>Website:</strong> <a href="https://itsmustafamr.github.io/">https://itsmustafamr.github.io/</a></li> -->
    </ul>
  </div>

  <div class="cv-section-card">
    <h2>Education</h2>
    <div class="cv-edu-item">
      <span class="cv-edu-years">August 2023 - Present</span>
      <div class="cv-edu-details">
        <strong>Ph.D. Candidate in Computer Science</strong><br>
        <span class="cv-edu-institution"><i class="fa fa-university"></i> Iowa State University, Ames, IA</span>
        <ul>
          <li>GPA: 3.93/4.00 (Expected Dec 2027)</li>
          <li><strong>Focus:</strong> LLM Agents &amp; Multi-Agent Systems, Foundation Model Evaluation, High-Performance Computing, Machine Learning</li>
          <li><strong>Relevant coursework:</strong> Advanced Machine Learning, Deep Learning, Parallel Computing, Algorithm Design, Distributed Systems</li>
        </ul>
      </div>
    </div>
    <div class="cv-edu-item">
      <span class="cv-edu-years">August 2023 - May 2026</span>
      <div class="cv-edu-details">
        <strong>Master of Science in Artificial Intelligence</strong><br>
        <span class="cv-edu-institution"><i class="fa fa-university"></i> Iowa State University, Ames, IA</span>
        <ul>
          <li>GPA: 3.92/4.00</li>
          <li>Thesis: <em>Benchmarking Tabular Foundation Models for Agricultural Yield Prediction</em> <a href="https://www.proquest.com/openview/7a110c11c46bf9ec92aae8ef776fd39a/1?pq-origsite=gscholar&amp;cbl=18750&amp;diss=y" target="_blank">[thesis]</a></li>
        </ul>
      </div>
    </div>
    <div class="cv-edu-item">
      <span class="cv-edu-years">July 2018 - July 2022</span>
      <div class="cv-edu-details">
        <strong>Bachelor of Science in Electrical and Electronics Engineering</strong><br>
        <span class="cv-edu-institution"><i class="fa fa-university"></i> APJ Abdul Kalam Technological University, Kerala, INDIA</span>
        <ul>
          <li>Dean's List</li>
        </ul>
      </div>
    </div>
  </div>

  <div class="cv-section-card">
    <h2>Experience</h2>
    <div class="cv-edu-item">
      <span class="cv-edu-years">August 2023 - August 2024</span>
      <div class="cv-edu-details">
        <strong>Graduate Teaching Assistant</strong><br>
        <span class="cv-edu-institution"><i class="fa fa-university"></i> Iowa State University, Department of Computer Science</span>
        <ul>
          <li>
            <strong>COM S 309 (Software Development Practices)</strong><br>
            <span class="cv-edu-years">Spring 2024</span><br>
            Mentored <strong>8 assigned teams (40+ students)</strong> through full-stack development projects using Spring Boot, React, and MySQL; conducted code reviews and debugging sessions.
          </li>
          <li>
            <strong>COM S 336 (Computer Graphics)</strong><br>
            <span class="cv-edu-years">Fall 2023</span><br>
            Led weekly office hours for <strong>60+ students</strong> on OpenGL rendering, shader programming, and ray tracing; maintained a <strong>4.8/5.0</strong> teaching rating.
          </li>
        </ul>
      </div>
    </div>
  </div>

  <div class="cv-section-card">
  <h2>Research</h2>
  <div class="cv-edu-item">
    <span class="cv-edu-years">August 2024 - Present</span>
    <div class="cv-edu-details">
      <strong>Graduate Research Assistant</strong><br>
      <span class="cv-edu-institution"><i class="fa fa-university"></i> Iowa State University - Translational AI Center (IdeaLab), Ames, IA</span>
      <ul>
        <li>
          <strong>CRAFT - Multi-Agent Text-to-Parametric CAD</strong> - <strong>IEEE ICLAD 2026 (Oral)</strong>
          [<a href="https://idealab-isu.github.io/CRAFT/" target="_blank">project page</a> | <a href="https://ieeexplore.ieee.org/abstract/document/11768123" target="_blank">paper</a> | <a href="https://github.com/idealab-isu/CRAFT" target="_blank">code</a>]<br>
          <ul>
            <li>
              Architected a <strong>fully traceable multi-agent LLM pipeline</strong> using <strong>LangGraph</strong> that turns natural language into executable, editable parametric CAD programs without task-specific training, with conditional execution paths, inter-agent communication protocols, and hierarchical task decomposition across <strong>six specialized agents</strong> (Reasoner, Planner, Compiler, Verifier, Repair, Assembler) and structured logging at every agent decision point.
            </li>
            <li>
              Built a <strong>verifier-driven self-repair loop</strong> in which compilation and geometric verification errors are routed back to the responsible agent for targeted correction, raising the OpenSCAD compile rate from <strong>68% to 89%</strong> and cutting failed builds by about two-thirds (32% to 11%).
            </li>
            <li>
              Designed a <strong>structured intermediate representation</strong> that keeps generated outputs editable (<strong>13.1 editable parameters per model</strong> vs. 0.1 for GPT-4o) and built benchmark and evaluation pipelines across three public datasets (NopSCADlib, ABC, Slice-100K), where CRAFT achieved the <strong>lowest Chamfer distance on all three</strong> against GPT-4o and GPT-5.2.
            </li>
            <li>
              Integrated a <strong>retrieval-augmented generation (RAG)</strong> pipeline with <strong>GPT-5</strong>, combining FAISS vector search over <strong>500+ domain artifacts</strong> with L2-normalized embeddings and caching, and built systematic evaluation pipelines for multi-agent reasoning quality.
            </li>
          </ul>
        </li>
        <li>
          <strong>VISTA-CAD - Vision-Informed Refinement of Parametric CAD</strong> - first author, under review at <strong>Computer-Aided Design (Elsevier)</strong>
          [<a href="https://arxiv.org/abs/2612.02631" target="_blank">paper</a> | <a href="https://drive.google.com/file/d/1pzl28H2VQS-UoCytQsQzbawTkXTMwGGT/view?usp=sharing" target="_blank">poster</a>]<br>
          <ul>
            <li>
              Extends CRAFT with a <strong>test-time refinement loop</strong>: CRAFT's pipeline generates the initial program, a <strong>vision-language model (VLM)</strong> proposes edits from renders at fixed camera views, and a <strong>deterministic judge</strong> scores each edit per view on silhouette, edges, and appearance, accepting it only if the average score improves and no view regresses beyond a set tolerance.
            </li>
            <li>
              Evaluated on three benchmarks in OpenSCAD and CadQuery (NopSCADlib, ABC, BenchCAD Vision2Code): raised mean IoU from <strong>0.44 to 0.57</strong> and cut Chamfer distance by <strong>42%</strong> over one-shot GPT-5.2 on 485 NopSCADlib parts, with <strong>2.3× as many editable parameters</strong> per program, and showed in ablations that a deterministic score outperforms a VLM verdict.
            </li>
          </ul>
        </li>
        <li>
          <strong>Reinforcement-learning fine-tuning for CAD (GRPO)</strong><br>
          Building a GRPO fine-tuning pipeline for a CAD vision-language model (<strong>InternVL3-8B</strong>) on verl with vLLM rollouts and a tiered geometric reward that rebuilds predicted CAD in OpenCascade, with training on SLURM and AWS GPUs.
        </li>
        <li>
          <strong>Tabular foundation models for crop yield</strong><br>
          Benchmarked <strong>TabPFNv2</strong> against AutoGluon and PyCaret on three agricultural datasets (about 123,000 samples) for an <a href="https://openreview.net/forum?id=f5XUPRARlG" target="_blank">AAAI 2026 workshop paper</a>, and co-authored a <a href="https://wur-ai.github.io/AgML-CY-Bench-dashboard/" target="_blank">global crop yield forecasting benchmark</a> (<strong>KDD 2027</strong>) of five modeling paradigms on 63 country-crop datasets covering 12,000+ regions, with a team in the Netherlands.
        </li>
        <li>
          <strong>LAAC - LLM as a Communicator</strong> - <strong>IEEE DISTILL 2025 (Oral)</strong><br>
          Developed an evaluation framework measuring the information fidelity of LLMs acting as communicators across multiple application domains, to detect "communication theater" in multi-agent LLM workflows.
        </li>
        <li>
          <strong>Distributed ML/LLM workflows on HPC</strong><br>
          Developed distributed training and inference workflows on university HPC (SLURM, Nova): multi-node GPU jobs, parallel data preprocessing, and reproducible experiment tracking with MLflow and Weights &amp; Biases across 1000+ concurrent tasks.
        </li>
        <li>
          <strong>TabPFN for Time-Series Forecasting on Industrial IoT</strong><br>
          Deployed the TabPFN foundation model on multivariate sensor streams across 1,300+ hierarchical units (68,200+ observations). Achieved state-of-the-art R² of 0.881 and RMSE of 7.1, outperforming traditional ML while reducing training time by ~100×. Demonstrated foundation model evaluation, benchmarking, and custom PyTorch training loops with gradient checkpointing; production stack included sliding-window inference, calibration, drift monitoring, and deployment-focused monitoring for robust performance.
        </li>
        <li>
          <strong>NeRF pipeline (non-standard turntable capture)</strong><br>
          Built a Neural Radiance Field pipeline for a stationary-camera, rotating-object setup: custom camera pose estimation and view synthesis, trained and evaluated on ISU HPC with multi-GPU acceleration. Extended with NeRF-SOS for self-supervised object segmentation—achieving &lt;2° reprojection error from 150 fixed-camera images, collaborative contrastive loss for zero-annotation 3D segmentation (15% IoU gain over supervised baselines), and SAM2-based masking (≈30% faster training), producing watertight meshes and per-object neural fields for CAD/robotics.
        </li>
        <li>
          <strong>Slice 100k work</strong><br>
          To generate cad designs from code prompts
        </li>
      </ul>
    </div>
  </div>
</div>

<div class="cv-section-card">
  <h2>Publications</h2>
  <ul>
    <li>
      <strong>M. M. Rafi*</strong>, A. Balu, A. Krishnamurthy: "VISTA-CAD: Vision-Informed Structured Text-to-Parametric CAD with Deterministic Verification", under review at <strong>Computer-Aided Design (Elsevier)</strong>. <a href="https://arxiv.org/abs/2612.02631" target="_blank">[paper]</a>
    </li>
    <li>
      M. Kallenberg, P. Janz, C. Jörges, V. Saxena, P. Poudel, <strong>M. M. Rafi</strong>, I. N. Athanasiadis: "Benchmarking the State of AI for Crop Yield Forecasting: A Global Assessment Across Modeling Paradigms", <strong>ACM SIGKDD 2027 (KDD '27)</strong>, to appear. <a href="https://wur-ai.github.io/AgML-CY-Bench-dashboard/" target="_blank">[project page]</a> <a href="https://arxiv.org/abs/2611.19330" target="_blank">[paper]</a> <a href="https://github.com/WUR-AI/AgML-CY-Bench-Modeling" target="_blank">[code]</a>
    </li>
    <li>
      <strong>M. M. Rafi*</strong>, A. Jignasu, M. Saraeian, C. Hegde, A. Balu, A. Krishnamurthy: "CRAFT: Corrective and Robust Multi-Agent Framework for Text-to-Parametric CAD", <strong>IEEE ICLAD 2026 (Oral)</strong>. <a href="https://idealab-isu.github.io/CRAFT/" target="_blank">[project page]</a> <a href="https://ieeexplore.ieee.org/abstract/document/11768123" target="_blank">[paper]</a> <a href="https://github.com/idealab-isu/CRAFT" target="_blank">[code]</a>
    </li>
    <li>
      <strong>M. M. Rafi*</strong>, T. Ayanlade, B. Ganapathysubramanian, S. Sarkar, A. Krishnamurthy, C. Hegde, A. Balu: "Benchmarking Tabular Foundation Models for Agricultural Yield Prediction", <strong>Agri AI Workshop, AAAI 2026</strong>. <a href="https://openreview.net/forum?id=f5XUPRARlG" target="_blank">[article]</a>
    </li>
    <li>
      <strong>M. M. Rafi*</strong>, A. Krishnamurthy, A. Balu: "Trustworthy LLM-Mediated Communication: Evaluating Information Fidelity in LLM as a Communicator (LAAC) Framework in Multiple Application Domains", <strong>IEEE DISTILL 2025 (Oral)</strong>. <a href="https://arxiv.org/abs/2511.04184" target="_blank">[article]</a>
    </li>
  </ul>
</div>

<div class="cv-section-card">
  <h2>Conference Experience</h2>
  <ul>
    <li>
      <strong>Oral Presentation</strong> - IEEE ICLAD 2026, Stanford University, Stanford, CA<br>
      <em>CRAFT: Corrective and Robust Multi-Agent Framework for Text-to-Parametric CAD</em>
      <a href="https://docs.google.com/presentation/d/1NSe4Z8NGDvkqyn5Wd0xudYVhICpOyLB2/preview" target="_blank">[slides]</a> <a href="https://ieeexplore.ieee.org/abstract/document/11768123" target="_blank">[paper]</a> <a href="https://idealab-isu.github.io/CRAFT/" target="_blank">[project page]</a>
    </li>
    <li>
      <strong>Minisymposium Talk</strong> - <a href="https://aescape2026.usacm.org" target="_blank">AESCAPE 2026</a> (USACM), Irving, TX
    </li>
    <li>
      <strong>Poster Presentation</strong> - NVIDIA GTC 2026, San Jose, CA<br>
      <em>Natural Language to 3D Geometric CAD: A Multi-Agent LLM Framework for Design Synthesis Using Hierarchical Decomposition</em>
      <a href="https://drive.google.com/file/d/1-qs7N_WnKxkOgNpsu7IW01a5wmsZcqZM/view?usp=sharing" target="_blank">[poster]</a>
    </li>
    <li>
      <strong>Poster Presentation</strong> - AAAI 2026 Conference and AgriAI Workshop, Singapore<br>
      <em>Benchmarking Tabular Foundation Models for Agricultural Yield Prediction</em>
      <a href="https://drive.google.com/file/d/1hGBrZkqeBBkstKY1awx23SR6e4V3WGoE/view?usp=sharing" target="_blank">[poster]</a> <a href="https://openreview.net/forum?id=f5XUPRARlG" target="_blank">[article]</a>
    </li>
    <li>
      <strong>Oral Presentation</strong> - 2025 IEEE International Conference on Distributed Intelligence at the Tactical and Logical Edge (IEEE DISTILL), Pittsburgh, PA<br>
      <em>Trustworthy LLM-Mediated Communication (LAAC)</em>
      <a href="https://docs.google.com/presentation/d/1Ygf0szrdtaWA3k92yk3-mChd_w-T1jyQ/preview" target="_blank">[slides]</a> <a href="https://arxiv.org/abs/2511.04184" target="_blank">[article]</a>
    </li>
  </ul>
</div>

<div class="cv-section-card">
  <h2>Technical Skills</h2>
  <div class="cv-skills-category">
    <h3><em>HPC &amp; Distributed</em></h3>
    <ul>
      <li>SLURM, MPI, OpenMP, CUDA, Multi-GPU/Multi-Node Training, Job Scheduling, Parallel Data Processing</li>
    </ul>
  </div>
  <hr>
  <div class="cv-skills-category">
    <h3><em>ML / AI Frameworks</em></h3>
    <ul>
      <li>PyTorch, TensorFlow, JAX, Hugging Face Transformers, LangChain, LangGraph, vLLM</li>
    </ul>
  </div>
  <hr>
  <div class="cv-skills-category">
    <h3><em>LLM Systems</em></h3>
    <ul>
      <li>Multi-Agent Orchestration, Tool/Function Calling, RAG Pipelines, FAISS Vector Search, LLM Evaluation &amp; Benchmarking, Prompt Engineering, RL Fine-tuning (GRPO), LLM APIs (GPT, Claude, Gemini)</li>
    </ul>
  </div>
  <hr>
  <div class="cv-skills-category">
    <h3><em>Vision &amp; 3D</em></h3>
    <ul>
      <li>NeRF, 3D Gaussian Splatting, Depth Estimation, Point Clouds, Stable Diffusion, SAM2, OpenCV, Parametric CAD (OpenSCAD, CadQuery, OpenCascade)</li>
    </ul>
  </div>
  <hr>
  <div class="cv-skills-category">
    <h3><em>Edge AI &amp; Embedded</em></h3>
    <ul>
      <li>NVIDIA Jetson Orin Nano, JetPack, llama.cpp, whisper.cpp, Piper TTS, On-Device Inference, Ollama</li>
    </ul>
  </div>
  <hr>
  <div class="cv-skills-category">
    <h3><em>Languages</em></h3>
    <ul>
      <li>Python, C++, CUDA C/C++, Bash, SQL, Java, JavaScript, Swift, C#</li>
    </ul>
  </div>
  <hr>
  <div class="cv-skills-category">
    <h3><em>Infrastructure &amp; Tools</em></h3>
    <ul>
      <li>Docker, Kubernetes, AWS, GCP, MLflow, Weights &amp; Biases, Git, Linux, CI/CD, Unity</li>
    </ul>
  </div>
  <hr>
  <div class="cv-skills-category">
    <h3><em>CAD &amp; Engineering Software</em></h3>
    <ul>
      <li>OpenSCAD, SolidWorks, ANSYS, FEA, CFD</li>
    </ul>
  </div>
  <hr>
  <div class="cv-skills-category">
    <h3><em>Data Analysis &amp; Visualization</em></h3>
    <ul>
      <li>Pandas, NumPy, Matplotlib, Plotly, Paraview, VTK</li>
    </ul>
  </div>
</div>

  <div class="cv-section-card">
    <h2>Projects</h2>
    <div class="cv-skills-category">
      <h3><em>Jarvis-home - Local AI Voice Assistant on Jetson Orin Nano</em></h3>
      <ul>
        <li>Built a fully on-device AI assistant with zero cloud dependency, combining <strong>whisper.cpp</strong> for speech-to-text, <strong>Gemma 4 E2B via llama.cpp</strong> for reasoning, and <strong>Piper TTS</strong> for synthesis. Designed a local intent router for lights, weather, and vision queries; now adding a wake word and conversation memory.</li>
        <li><em>Jetson Orin Nano, JetPack, llama.cpp, whisper.cpp, Piper, Edge AI</em></li>
        <li>
          <a href="https://github.com/itsMustafamr/Jarvis-home">Code</a> |
          <a href="/projects/jarvis-home/">Project Page</a> |
          <a href="/images/Jarvis_v1.gif">Main GIF</a> |
          <a href="/images/Jarvis_highlight.png">Highlight Image</a>
        </li>
      </ul>
    </div>
    <hr>
    <div class="cv-skills-category">
      <h3><em>narrAIt - Agentic Accessibility Companion for macOS</em></h3>
      <ul>
        <li>Co-developed an AI-powered accessibility assistant using <strong>Claude Computer Use</strong> that explains on-screen elements in real time and answers voice questions in context, pointing users to exact interaction targets without taking over control.</li>
        <li>Won <strong>3rd Place</strong> at <strong>Swan Hacks Spring 2026</strong>, with a <strong>$1,200 prize and NVIDIA Jetson Orin Nano</strong> (per team member).</li>
        <li><em>Swift, macOS, Agentic AI, Computer Use, Voice Interface</em></li>
        <li>
          <a href="https://github.com/rah757/NarrAIt">Code</a> |
          <a href="https://devpost.com/software/celsius?ref_content=user-portfolio&ref_feature=in_progress">Devpost</a> |
          <a href="https://www.youtube.com/watch?v=K0vZgihtcT0&t=1s">Demo Video</a> |
          <a href="https://docs.google.com/presentation/d/1uhTLyZ0vBhjXIZ48vhbOrL5uvWWz7O2P/edit?usp=sharing&ouid=110093744032910100745&rtpof=true&sd=true">Document (PPT)</a> |
          <a href="/images/narrait-highlight.png">Highlight Image</a>
        </li>
      </ul>
    </div>
    <hr>
    <div class="cv-skills-category">
      <h3><em>VoiceForge VR - Voice-Driven Virtual Reality Interaction</em></h3>
      <ul>
        <li>Built an interactive Unity VR experience targeting <strong>Google Cardboard on iPhone</strong>, with FPS locomotion, gaze-based UI for stereo mode, and voice-prompt-to-STL generation in-world. Focused on intuitive in-world controls and natural interaction flow for low-cost mobile VR.</li>
        <li><em>Unity, C#, VR, HCI, Voice Interface</em></li>
        <li>
          <a href="https://drive.google.com/file/d/18W6rAzLZePAvoGty4ZKCC9fdKEBuLCBx/view?usp=drive_link">Demo Video</a> |
          <a href="https://drive.google.com/file/d/1euOrsBzDhWS_mw3z9FvmVwaBKzhVdCCJ/view?usp=sharing">Document (Final Report)</a> |
          <a href="/images/voiceforgevr-highlight.png">Highlight Image</a>
        </li>
      </ul>
    </div>
    <hr>
    <div class="cv-skills-category">
      <h3><em>Distributed 3D Gaussian Splatting &amp; Neural Rendering on HPC</em></h3>
      <ul>
        <li>Investigated multi-GPU training performance for neural radiance fields and 3D Gaussian Splatting on Iowa State's Nova cluster using SLURM; benchmarked scaling efficiency across node configurations with MPI-based communication and conducted controlled experiments on rendering quality vs. compute tradeoffs.</li>
        <li><em>SLURM, MPI, Multi-GPU, 3DGS, NeRF</em></li>
      </ul>
    </div>
    <hr>
    <div class="cv-skills-category">
      <h3><em>LLM-Mediated Communication Framework (LAAC)</em></h3>
      <ul>
        <li>Developed a trustworthy communication framework addressing "communication theater" problems in multi-agent LLM workflows; designed evaluation pipelines measuring information fidelity across multiple application domains with systematic benchmarking on reasoning quality.</li>
        <li>
          <a href="https://arxiv.org/abs/2511.04184">arXiv</a>
        </li>
      </ul>
    </div>
    <hr>
    <div class="cv-skills-category">
      <h3><em>TraitViz - PubMed Annotation Visualizer</em></h3>
      <ul>
        <li>Co-built a web app that pulls <strong>PubMed</strong> papers by ID or keyword, highlights genes, diseases, and traits using a <strong>SciSpacy NER</strong> model plus a custom trait dictionary, and draws interactive dependency parses.</li>
        <li><em>Python, Flask, SciSpacy, NLP, NER</em></li>
        <li>
          <a href="https://github.com/itsMustafamr/Trait_viz">Code</a> |
          <a href="https://drive.google.com/file/d/1wzDS9u8cviT64zE-Q7tGQ-R3j_JVRqAl/view">Document</a> |
          <a href="https://drive.google.com/file/d/1VgLaa-IEnpmoosXLQAObGagAZwdehDUu/view">Video</a>
        </li>
      </ul>
    </div>
    <hr>
    <div class="cv-skills-category">
      <h3><em>CNN Visualization using CUDA and OpenGL</em></h3>
      <ul>
        <li>Interactive system inspecting CNN intermediate layers with <strong>per-layer activation maps</strong> and filter weights. Implemented forward hooks and epoch snapshots for real-time training introspection.</li>
        <li><em>PyTorch, CUDA, OpenGL, CuPy/PyCUDA, GLFW</em></li>
        <li>
          <a href="https://github.com/tre3x/CNN_Viz">Code</a> |
          <a href="https://drive.google.com/file/d/1xwwAuCXOdzLab0-nhCCaZ0imfJHVx0of/view?usp=sharing">Video</a> |
          <a href="https://drive.google.com/file/d/1n_TNCCo-95ut_TST6ZYyh7vEp6841nB3/view?usp=sharing">Document</a>
        </li>
      </ul>
    </div>
    <hr>
    <div class="cv-skills-category">
      <h3><em>Prompt-to-Perception Pipeline</em></h3>
      <ul>
        <li>Built an end-to-end system with prompt refinement (<strong>T5-Small</strong> fine-tuning), <strong>Stable Diffusion 2.1</strong> synthesis, and <strong>SAM2</strong> segmentation. Achieved <strong>3× ROUGE score improvement</strong> and <strong>0.72</strong> prompt-image alignment.</li>
        <li>
          <a href="https://drive.google.com/file/d/1VSBz1eQgYxSWjtFrwq7wmQGh1h4VorDc/view?usp=sharing">Document</a>
        </li>
      </ul>
    </div>
    <hr>
    <div class="cv-skills-category">
      <h3><em>Diseased Plant Detection: Comparative Deep Learning Study</em></h3>
      <ul>
        <li>Trained and evaluated <strong>ResNet50</strong>, <strong>VGG16</strong>, and a custom CNN for plant disease classification across <strong>38 classes</strong> on a large-scale plant disease dataset; benchmarked architectures on accuracy, training stability, and inference latency.</li>
        <li><em>PyTorch, ResNet50, VGG16, Transfer Learning</em></li>
        <li><a href="https://drive.google.com/file/d/1xIN8EN7gbcpu1FSt5s0U76oeCbJRlQta/view?usp=sharing">Document</a></li>
      </ul>
    </div>
  </div>

  <div class="cv-section-card">
    <h2>Leadership, Certifications &amp; Awards</h2>
    <div class="cv-skills-category">
      <h3><em>Leadership</em></h3>
      <ul>
        <li><strong>GPSS Executive Conference Chair &amp; CS Senator</strong>, Graduate and Professional Student Senate, Iowa State University (Fall 2026) - elected to lead the <a href="https://www.gpss.iastate.edu/conference" target="_blank">annual graduate research conference</a> (Feb 2027)</li>
      </ul>
    </div>
    <hr>
    <div class="cv-skills-category">
      <h3><em>Certifications</em></h3>
      <ul>
        <li><strong>NVIDIA DLI: CUDA C/C++ Fundamentals for Accelerated Computing</strong> - Score: 98% <a href="https://learn.nvidia.com/certificates?id=sW-LDp3hQ5Od5tNjOoNwKQ" target="_blank">[Certificate]</a></li>
        <li><strong>MLOps: Machine Learning in Practice</strong> (Digital Badge, Nov 2024, Translational AI Center, ISU) - production ML pipeline</li>
        <li><strong>Neural Radiance Fields &amp; Implicit Neural Representations</strong> (Digital Badge, May 2025, TrAC, ISU)</li>
        <li><strong>Complete Python With DSA Bootcamp by Krish Naik, Udemy</strong> (In progress)</li>
        <li><strong>Complete Machine Learning, NLP Bootcamp with MLOps and Deployment by Krish Naik, Udemy</strong> (In progress)</li>
      </ul>
    </div>
    <hr>
    <div class="cv-skills-category">
      <h3><em>Awards</em></h3>
      <ul>
        <li>
          <strong>"Poster That Stood Out" Award, Iowa State AI Student Research Symposium 2026:</strong> for <strong>VISTA-CAD</strong><br>
          <a href="https://drive.google.com/file/d/1pzl28H2VQS-UoCytQsQzbawTkXTMwGGT/view?usp=sharing">Poster</a> | <a href="https://d4.cs.iastate.edu/event/2026/ai-student-research-symposium">Event</a>
        </li>
        <li>
          <strong>3rd Place, Swan Hacks Spring 2026:</strong> <em>narrAIt</em> (agentic accessibility companion for macOS); received <strong>$1,200</strong> and an <strong>NVIDIA Jetson Orin Nano</strong> (per team member)<br>
          <a href="https://swan-hacks-spring-2026.devpost.com/">Hackathon</a> | <a href="https://devpost.com/software/celsius?ref_content=user-portfolio&ref_feature=in_progress">Project</a> | <a href="https://www.youtube.com/watch?v=K0vZgihtcT0&t=1s">Demo</a>
        </li>
        <li>
          <strong>Winner, Applied AI Challenge 2026:</strong> <em>AI-Assisted Making Award</em> ($1,000), for <strong>StudyBuddy</strong> - an AI-driven 3D-printable desk organizer system<br>
          <a href="https://drive.google.com/file/d/1T2295TaWJTAw5y4iPtA4K95SfgqSBv1v/view?usp=sharing">Certificate</a>
        </li>
        <li>
          <strong>Winner, Applied AI Challenge 2025:</strong> <em>Social Impact Award</em> ($1,500), for <strong>Karma AI</strong> - a multimodal assistant prototype for people with vision loss (about 7 million in the U.S., per CDC)<br>
          <a href="https://github.com/rah757/KarmaAI">Code</a> | <a href="https://www.canva.com/design/DAGjaj5kX14/2f9-IAWV0LZ4p8TBO0g-Xw/view?utlId=hd404c7e05e#4">Demo</a>
        </li>
        <li><strong>Constellation Prize</strong> (Top 4/30+ teams), Ivy Data Visualization &amp; Storytelling Case Competition, Ivy College of Business</li>
        <li><strong>2nd Place, Fall 2023 Coding Contest</strong>, CSE Programming Club</li>
      </ul>
    </div>
  </div>

  <div class="cv-section-card">
    <h2>Contact</h2>
    <ul style="list-style-type: none; padding-left: 0;">
      <li><strong>Email:</strong> <a href="mailto:mr.mohdmustafa007@gmail.com">mr.mohdmustafa007@gmail.com</a></li>
      <li><strong>Mobile:</strong> +1-515-916-9595</li>
      <li><strong>GitHub:</strong> <a href="https://github.com/itsMustafamr" target="_blank">itsMustafamr</a></li>
      <li><strong>LinkedIn:</strong> <a href="https://linkedin.com/in/mohammed-musthafa-r/" target="_blank">LinkedIn</a></li>
    </ul>
  </div>

</div>
