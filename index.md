---
layout: default
---

<!-- About Profile Section -->
<section class="section" id="about">
  <img class="profile-pic" src="{{ '/images/profile.jpg' | relative_url }}" alt="Indraneel Ghosh">
  <h1>Indraneel Ghosh</h1>
  <p>I currently work on various aspects of fleet quality and reliability for all AWS EC2 GPU UltraServers products. Prior to this, I led efforts related to building Kubernetes and Slurm AI Hypercomputer platforms at Google with a focus on running distributed training and inference workloads on GPU and TPU clusters. I have experience building and scaling consumer video platforms from my first stint at Amazon where I worked on expanding installment based payment method accessibility and scaling an ads-powered streaming service from 0 to 2 million+ DAU. I worked on content/ad recommendation systems, video streaming, and payments systems to support various growth initiatives for Amazon's video services (Prime Video, MX Player). I graduated in Computer Science from BITS Pilani (Class of 2021).</p>

  <h3>Profile Info</h3>
  <ul class="info-list">
    <li><strong>Email:</strong> <span>indraneel.ghosh1998@gmail.com</span></li>
    <li><strong>Alt Email:</strong> <span>f2016938@pilani.bits-pilani.ac.in</span></li>
    <li><strong>LinkedIn:</strong> <span><a href="https://in.linkedin.com/in/indraneel-ghosh-38866b133" target="_blank">indraneel-ghosh-38866b133</a></span></li>
    <li><strong>GitHub:</strong> <span><a href="https://www.github.com/ighosh98" target="_blank">ighosh98</a></span></li>
  </ul>

  <h3>Skills</h3>
  <div class="skills-list">
    <span class="skill-tag">C/C++</span>
    <span class="skill-tag">Python</span>
    <span class="skill-tag">Java</span>
    <span class="skill-tag">JavaScript</span>
    <span class="skill-tag">Terraform</span>
    <span class="skill-tag">PyTorch</span>
    <span class="skill-tag">JAX</span>
  </div>

  <a href="{{ '/Trimmed_Resume.pdf' | relative_url }}" class="btn" target="_blank">View Resume</a>
</section>

<!-- Experience Section -->
<section class="section" id="experience">
  <h2>Experience</h2>
  <div class="timeline">

    <div class="timeline-item">
      <div class="timeline-header">
        <span class="timeline-title">Software Engineer</span>
        <span class="timeline-date">Jul 2025 - Present</span>
      </div>
      <div class="timeline-subtitle">AWS &middot; Seattle, USA</div>
      <div class="timeline-content">
        <ul>
          <li>Improved fleetwide anomaly detection and monitoring systems to reduce the number of reported false positives and negatives. Evangelised A/B testing based monitoring to arrive at better calibrated health signals. These optimisations helped improve fleet utilisation by 5% while not increasing customer escalations.</li>
          <li> Migrated repair systems to a fault-tolerant graph implementation to help reduce repair times by 37% and reduced average time to detection by 28%. This re-design was required to support the complexity of rack scale systems. Worked with Data Center teams to build and expand the required systems to support xx new regions and scale capacity by yyyy%.</li>
          <li>Built a hardware profiling system to track component coverage for all GPU UltraServers. Used these insights to improve test suite quality to catch regressions earlier.</li>
          <li>Used profiling, stress, and fault injection on inference and training workloads to separate AWS-owned hardware and firmware failures from customer-owned workload design issues. Improved classification reduced hardware Annual Failure Rate (AFR) by 12% while maintaining the industry's best Mean Time to Failure.</li>
          <li> Built monitoring solutions for rack scale E/W HPC networking protocols like ROCE and EFA to measure and detect performance regressions. Having worked with the VPC networking team in the past, I was able to drive cross org initiatives to optimise data center processes that reduced the packet drop rates for customers running cross rack training workloads by 3%. </li>
          <li> Worked on the networking control plane with a focus on supporting east-west HPC communication protocols traffic like EFA. My work was focused on building systems for noisy neighbor detection, performance measurement and optimising resource/memory utilisation for EFA the networking submodule running on the Nitro Card. <strong>Every network packet interacting with AWS used this module(For context, AWS serves &gt;30% of public internet traffic).</strong> </li>
        </ul>
      </div>
    </div>

    <div class="timeline-item">
      <div class="timeline-header">
        <span class="timeline-title">Software Engineer 3</span>
        <span class="timeline-date">Sep 2024 - Jul 2025</span>
      </div>
      <div class="timeline-subtitle">Google &middot; Hyderabad, India</div>
      <div class="timeline-content">
        <ul>
          <li>Led New Product Introduction (NPI) launches for key GPU and TPU clusters including A3 Ultra, A4, A4X, and TPU v6e. Received multiple peer and spot bonuses for improving platform reliability and customer onboarding/support workflows.</li>
          <li>Built managed Kubernetes and Slurm orchestration platforms for massive AI training workloads. Developed solutions for optimizing reliability, observability, and scale testing.</li>
          <li>Designed and implemented the first version of the Topological Aware Job Scheduling algorithm used in Kueue for optimising training workloads on Kubernetes for customers and improving compute utilisation for training workloads of Google's open source LLMs like [maxtext](https://github.com/AI-Hypercomputer/maxtext). Received a spot and peer bonus for this work.</li>
          <li>Worked on <a href="https://github.com/ai-hypercomputer/gpu-recipes" target="_blank">developing GPU recipes</a> for model fine tuning use cases that help drive GCP adoption for small and medium business use cases.</li>
        </ul>
      </div>
    </div>

    <div class="timeline-item">
      <div class="timeline-header">
        <span class="timeline-title">Software Development Engineer</span>
        <span class="timeline-date">Jan 2021 - Sep 2024</span>
      </div>
      <div class="timeline-subtitle">Amazon &middot; Bangalore, India</div>
      <div class="timeline-content">
        <ul>
          <li>Worked on building primitives that helped accelerate launching installment-based payment methods faster. My work was focused on developing a config-powered backend service to accelerate Prime Video Payment expansion globally to reduce the time it took to ship new payment method. We drove down partner team interaction time by 45% by this effort. This project was one of the key payments initiatives responsible for driving Prime Video's profitability and involved a team of 12 developers.</li>
          <li>Built miniTV's ads recommendation system for shoppable ads. My work here was focused on using Opensearch's approximate KNN search algorithm to recommend right products for the right scenes. This service is still in use in production today.</li>
          <li>Built miniTV's first content recommendation systems which helped drive up engagement by 9% for the platform.This project was challenging as there was an emphasis in proving that ML models could deliver higher net revenue as compared to the marketing team's aggregation based statistical model which was primarily focused on advertising dollars and content freshness. We were able to beat the competition on engagement and eventually even on revenue metrics by improving the ads fill rate to completely migrate to an ML based ranking system. Amazon's ML service development primitives was not as mature, so I had to work with central platform teams to drive adoption of FastAPI and our results served as a case study for internal teams. Our team consisted of 2 SDE-2s, 1 Senior Applied Scientist and 1 SDE-1.</li>
          <li>Optimized ads targeting and fill rates for miniTV which led to 20% growth in video ads ARR. This project was primarily driven to beat the competing content recommendation solution by improving monetization of older content on the platform. First did a POC using generic ads using Amazon's ads SDK and then worked with multiple cross functional stakeholders like TPMs,PMs and central ads teams to align incentives for multiple teams and fill the pool of ads and beat the competition. </li>
          <li> Worked on building the first video streaming experience for miniTV that scaled to support 2 million TPS(now MX Player). My focus was primarily on choosing the right video player to serve customers on low internet traffic. This involved a lot of work around video encoding optimisations and UX metrics measurement.</li>
          <li>Designed and implemented Amazon's first React Native RecyclerListView solution, now adopted globally by multiple internal teams.</li>
        </ul>
      </div>
    </div>

    <div class="timeline-item">
      <div class="timeline-header">
        <span class="timeline-title">Open Source Developer</span>
        <span class="timeline-date">May 2021 - Aug 2021</span>
      </div>
      <div class="timeline-subtitle">Google Summer of Code</div>
      <div class="timeline-content">
        <ul>
          <li>Worked with the National Resource for Network Biology (NRNB), USA, developing a gene enrichment application integrated into Cytoscape's core distribution.</li>
          <li>Contributed open-source code selected as one of Google's top GSoC initiatives in 2021.</li>
        </ul>
      </div>
    </div>

  </div>
</section>

<!-- Education Section -->
<section class="section" id="education">
  <h2>Education</h2>
  <div class="timeline">

    <div class="timeline-item">
      <div class="timeline-header">
        <span class="timeline-title">B.E. (Hons) Computer Science</span>
        <span class="timeline-date">Class of 2021</span>
      </div>
      <div class="timeline-subtitle">BITS Pilani &middot; Pilani, India</div>
      <div class="timeline-content">
        <p>CGPA: 8.48/10</p>
        <p>Coursework: Neural Networks and Fuzzy Logic, Design & Analysis of Algorithms, Operating Systems, Compiler Design, Machine Learning, Linear Algebra.</p>
      </div>
    </div>

    <div class="timeline-item">
      <div class="timeline-header">
        <span class="timeline-title">High Secondary School (Grade XII)</span>
        <span class="timeline-date">Class of 2013</span>
      </div>
      <div class="timeline-subtitle">PACE Junior Science College &middot; Mumbai, India</div>
      <div class="timeline-content">
        <p>PCM with Electrical Maintenance. Board Topper in Electrical Maintenance (98.89 percentile).</p>
      </div>
    </div>

    <div class="timeline-item">
      <div class="timeline-header">
        <span class="timeline-title">Senior Secondary School (Grade X)</span>
        <span class="timeline-date">Class of 2011</span>
      </div>
      <div class="timeline-subtitle">Apeejay School &middot; Mumbai, India</div>
      <div class="timeline-content">
        <p>Percentage: 96.4. Awarded Academic Scholarship for ranking in the top 10 candidates.</p>
      </div>
    </div>

  </div>
</section>

<!-- Contact Section -->
<section class="section" id="contact">
  <h2>Contact</h2>
  <p>I'd love to hear from you. Feel free to reach out via email or connect with me on LinkedIn.</p>
  <p>Email: <a href="mailto:indraneel.ghosh1998@gmail.com">indraneel.ghosh1998@gmail.com</a></p>
</section>
