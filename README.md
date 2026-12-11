<!-- ===================================================================
     Homepage content. Jekyll renders this file as the index page.
     Sections: about → statement → research interests → interests box → publications (news lives in _includes/news.html)
     Edit tips:
       • News: edit _includes/news.html (shown in the sidebar).
       • Publications: copy one <div class="publication"> block. Status pills:
         pill--published | pill--preprint | pill--workshop
     =================================================================== -->

## About me

I am an Applied Scientist at Amazon AWS. I received my Ph.D. in Information Science from the University of Wisconsin–Madison in 2026, advised by Dr. [Jacob Thebault-Spieker](https://jacob.thebault-spieker.com) in the [Collaborative Computing Group](https://collab.ischool.wisc.edu), and earlier earned B.S. degrees in Information Science and Psychology at Peking University, where I worked with Dr. [Pengyi Zhang](https://scholar.google.com/citations?user=fL6FUdkAAAAJ&hl=en). My work appears in both HCI venues (CHI, CSCW, FAccT) and AI venues (AAAI, NeurIPS). Here is my [CV](assets/cv/Zihan_CV-32.pdf).

<div class="hero" id="top">
  <h2 class="hero-title">Making AI faithful to the people, places, and communities it describes.</h2>
  <p class="hero-lead">
    My work spans <mark>human-grounded evaluation</mark> of what models know and where they fail,
    <mark>grounding and retrieval</mark> that tie model outputs to real evidence, and <mark>alignment and training</mark>
    that teach models to stay faithful, working on both sides of the problem: fieldwork and large-scale human experiments
    to define what "good" means, then benchmark construction, multimodal pipelines, and model training to deliver it.
  </p>
</div>

<div class="interests" id="interests">
  <span class="eyebrow">Research interests</span>
  <span class="chip">LLM evaluation and auditing</span>
  <span class="chip">Human-centered AI</span>
  <span class="chip">Grounding and retrieval</span>
  <span class="chip">Verifiable reasoning and RL</span>
  <span class="chip">Social computing</span>
  <span class="chip">Platform governance</span>
  <span class="chip">Place-based computing</span>
</div>

<div class="callout" id="opportunities">
  <p>If your work touches any of these directions, I would be glad to hear from you: send me an <a href="mailto:zihan.gao@wisc.edu">email</a> and we can set up a call.</p>
  <ul class="callout-list">
    <li><strong>Evaluating and aligning AI</strong> with how people actually judge quality</li>
    <li><strong>Grounding models in real-world data</strong>: local communities, local news, places, languages, and the media people produce</li>
    <li><strong>Agents and multi-turn systems</strong> that stay consistent, verifiable, and trustworthy</li>
    <li><strong>Responsible and participatory AI</strong>: who AI serves, who it misses, and who gets a say</li>
  </ul>
</div>

## Publications

<p class="pub-legend">* co-first author</p>

<h3 class="pub-year">2026</h3>

<div class="publication" id="pub-townie">
  <img src="assets/images/publications/cscw2026_tourist_townie.jpg" alt="Is Your Chatbot a Tourist or a Townie?" class="publication-image" />
  <div class="publication-content">
    <div class="publication-title">Is Your Chatbot a Tourist or a Townie? Quantifying Geographic and Localness Disparities in LLM Representations of Place</div>
    <div class="publication-authors"><strong>Zihan Gao</strong>, Jacob Thebault-Spieker</div>
    <div class="publication-venue"><a class="pill pill--published" href="https://cscw.acm.org/2026/" target="_blank" rel="noopener noreferrer">ACM CSCW 2026</a> <span class="award-badge"><span aria-hidden="true">🏅</span> Method Recognition Award</span> <a class="pub-link" href="https://dl.acm.org/doi/10.1145/3788058" target="_blank" rel="noopener noreferrer">PDF</a></div>
    <div class="publication-teaser">Across 12,000+ questions and 372 counties, LLM local knowledge splits along the urban–rural divide, in directions that depend on the content source, and is weakest on the relational and cognitive dimensions people rely on most.</div>
  </div>
</div>

<div class="publication" id="pub-placeweave">
  <img src="assets/images/publications/chi2026_placeweave.jpg" alt="PlaceWeave" class="publication-image" />
  <div class="publication-content">
    <div class="publication-title">PlaceWeave: Understanding Place Through Social Video Narratives and Graph-Enhanced Local Knowledge</div>
    <div class="publication-authors"><strong>Zihan Gao</strong>, Jacob Thebault-Spieker</div>
    <div class="publication-venue"><a class="pill pill--published" href="https://chi2026.acm.org/" target="_blank" rel="noopener noreferrer">ACM CHI 2026</a> <a class="pub-link" href="https://dl.acm.org/doi/10.1145/3772318.3791894" target="_blank" rel="noopener noreferrer">PDF</a></div>
    <div class="publication-teaser">A planning assistant grounded in a provenance-linked place knowledge graph built from 6,250 community videos; a within-subjects study shows more local-feeling plans and better-calibrated trust than a fragmented toolchain.</div>
  </div>
</div>

<div class="publication" id="pub-facct">
  <img src="assets/images/publications/facct26.jpg" alt="The Labor of Language" class="publication-image" />
  <div class="publication-content">
    <div class="publication-title">The Labor of Language: Auditing Dialectal Erasure and the Repair Burden in Swahili Machine Translation</div>
    <div class="publication-authors"><strong>Zihan Gao*</strong>, Yinka Ajibola*, Jacob Thebault-Spieker</div>
    <div class="publication-venue"><a class="pill pill--published" href="https://facctconference.org/2026/" target="_blank" rel="noopener noreferrer">ACM FAccT 2026</a> <a class="pub-link" href="https://dl.acm.org/doi/10.1145/3805689.3812214" target="_blank" rel="noopener noreferrer">PDF</a></div>
    <div class="publication-teaser">Machine translation erases Swahili dialects and shifts the labor of repair onto the speakers whose varieties it fails to represent.</div>
  </div>
</div>

<div class="publication" id="pub-localbench">
  <img src="assets/images/publications/aaai2026_localbench.jpg" alt="LocalBench" class="publication-image" />
  <div class="publication-content">
    <div class="publication-title">LocalBench: Benchmarking LLMs on County-Level Local Knowledge and Reasoning</div>
    <div class="publication-authors"><strong>Zihan Gao</strong>, Yifei Xu, Jacob Thebault-Spieker</div>
    <div class="publication-venue"><a class="pill pill--published" href="https://aaai.org/conference/aaai/aaai-26/" target="_blank" rel="noopener noreferrer">AAAI 2026</a> <a class="pub-link" href="https://arxiv.org/pdf/2511.10459" target="_blank" rel="noopener noreferrer">PDF</a> <a class="pub-link" href="https://github.com/MadCollab/LocalBench/tree/main" target="_blank" rel="noopener noreferrer">Code</a> <a class="pub-link" href="https://doi.org/10.48448/mbqn-eg57" target="_blank" rel="noopener noreferrer">Poster</a></div>
    <div class="publication-teaser">The first county-level benchmark of LLM local knowledge: 14,782 questions across 526 U.S. counties. The best model reaches 56.8% on narrative and 15.5% on numerical questions; scale and web search do not close the gap.</div>
  </div>
</div>

<div class="publication" id="pub-labelers">
  <img src="assets/images/publications/cscw2026_labelers.jpg" alt="Who Governs the Labelers? Measurement workflow" class="publication-image" />
  <div class="publication-content">
    <div class="publication-title">Who Governs the Labelers? Auditing Policy Transparency, Coverage, and Sustainability in Bluesky's Stackable Moderation Ecosystem</div>
    <div class="publication-authors"><strong>Zihan Gao</strong></div>
    <div class="publication-venue"><a class="pill pill--published" href="https://sites.google.com/view/workshop-compass26/program" target="_blank" rel="noopener noreferrer">COMPASS@ACM CSCW 2026</a> <a class="pub-link" href="https://sites.google.com/view/workshop-compass26/program" target="_blank" rel="noopener noreferrer">Workshop</a></div>
    <div class="publication-teaser">An audit of community-run moderation labelers on Bluesky: how transparent their policies are, what they cover, and whether they can be sustained.</div>
  </div>
</div>

<h3 class="pub-year">2025</h3>

<div class="publication" id="pub-turing">
  <img src="assets/images/publications/preprint_turing_test_localness.jpg" alt="A Turing Test for Localness" class="publication-image" />
  <div class="publication-content">
    <div class="publication-title">A Turing Test for "Localness": Conceptualizing, Defining, and Recognizing Localness in People and Machines</div>
    <div class="publication-authors"><strong>Zihan Gao</strong>, Justin Cranshaw, Jacob Thebault-Spieker</div>
    <div class="publication-venue"><a class="pill pill--published" href="https://arxiv.org/abs/2505.07282" target="_blank" rel="noopener noreferrer">Preprint</a> <a class="pub-link" href="https://arxiv.org/pdf/2505.07282" target="_blank" rel="noopener noreferrer">arXiv</a></div>
    <div class="publication-teaser">A 230-participant imitation game yields the Localness Conceptual Framework and shows that localness is an affirmative, socially conferred status that LLMs fail to earn.</div>
  </div>
</div>

<div class="publication" id="pub-collective">
  <img src="assets/images/publications/neurips2025_collective_narrative.jpg" alt="Collective Narrative Grounding" class="publication-image" />
  <div class="publication-content">
    <div class="publication-title">Collective Narrative Grounding: Community-Coordinated Data Contributions to Improve Local AI Systems</div>
    <div class="publication-authors"><strong>Zihan Gao*</strong>, Mohsin Yar Khan Yousufi*, Jacob Thebault-Spieker</div>
    <div class="publication-venue"><a class="pill pill--published" href="https://acaworkshop.github.io/" target="_blank" rel="noopener noreferrer">ACA@NeurIPS 2025</a> <a class="pub-link" href="https://openreview.net/pdf?id=2ZRwKlGSDa" target="_blank" rel="noopener noreferrer">PDF</a> <a class="pub-link" href="assets/posters/nips2025_poster.pdf" target="_blank" rel="noopener noreferrer">Poster</a></div>
    <div class="publication-teaser">76.7% of audited LocalBench errors fall in categories that community-held narratives could address; a contribution protocol, a narrative-unit schema, and a pilot in Atlanta take the first step toward the remedy.</div>
  </div>
</div>

<div class="publication" id="pub-narrative">
  <img src="assets/images/publications/cscw2025_narrative_grounding.jpg" alt="From Fact-Checking to Narrative Grounding" class="publication-image" />
  <div class="publication-content">
    <div class="publication-title">From Fact-Checking to Narrative Grounding: Toward Local Narrative Infrastructures for Epistemic Justice</div>
    <div class="publication-authors"><strong>Zihan Gao</strong>, Jacob Thebault-Spieker</div>
    <div class="publication-venue"><a class="pill pill--published" href="https://cscw2025infodisorder.netlify.app/" target="_blank" rel="noopener noreferrer">Beyond Information@ACM CSCW 2025</a> <a class="pub-link" href="assets/papers/CSCW2025b.pdf" target="_blank" rel="noopener noreferrer">PDF</a></div>
  </div>
</div>

<div class="publication" id="pub-clips">
  <img src="assets/images/publications/cscw2025_clips_communities.jpg" alt="From Clips to Communities" class="publication-image" />
  <div class="publication-content">
    <div class="publication-title">From Clips to Communities: Fusing Social Video into Knowledge Graphs for Localness-Aware LLMs</div>
    <div class="publication-authors"><strong>Zihan Gao</strong>, Jiaying "Lizzy" Liu, Yifei Xu, Jacob Thebault-Spieker</div>
    <div class="publication-venue"><a class="pill pill--published" href="https://cscw.acm.org/2025/" target="_blank" rel="noopener noreferrer">ACM CSCW 2025 Companion (poster)</a> <a class="pub-link" href="https://dl.acm.org/doi/epdf/10.1145/3715070.3749277" target="_blank" rel="noopener noreferrer">PDF</a></div>
  </div>
</div>

<h3 class="pub-year">2024</h3>

<div class="publication" id="pub-mentalmaps">
  <img src="assets/images/publications/cscw2024_mental_maps.jpg" alt="Journeying Through Sense of Place" class="publication-image" />
  <div class="publication-content">
    <div class="publication-title">Journeying Through Sense of Place with Mental Maps: Characterizing Changing Spatial Understanding and Sense of Place During Migration for Work</div>
    <div class="publication-authors"><strong>Zihan Gao</strong>, Justin Cranshaw, Jacob Thebault-Spieker</div>
    <div class="publication-venue"><a class="pill pill--published" href="https://cscw.acm.org/2024/" target="_blank" rel="noopener noreferrer">ACM CSCW 2024</a> <a class="pub-link" href="https://dl.acm.org/doi/10.1145/3687042" target="_blank" rel="noopener noreferrer">PDF</a></div>
    <div class="publication-teaser">A longitudinal study of twelve labor migrants before and after relocation: mental maps widen but lose detail, accuracy, and attachment, and movers rebuild with tools never designed for the job.</div>
  </div>
</div>

<div class="publication" id="pub-suspension">
  <img src="assets/images/publications/cscw2024_social_media_deplatform.jpg" alt="Investigating Influential Users' Responses to Permanent Suspension" class="publication-image" />
  <div class="publication-content">
    <div class="publication-title">Investigating Influential Users' Responses to Permanent Suspension on Social Media</div>
    <div class="publication-authors"><strong>Zihan Gao</strong>, Jacob Thebault-Spieker</div>
    <div class="publication-venue"><a class="pill pill--published" href="https://cscw.acm.org/2024/" target="_blank" rel="noopener noreferrer">ACM CSCW 2024</a> <a class="pub-link" href="https://dl.acm.org/doi/10.1145/3637356" target="_blank" rel="noopener noreferrer">PDF</a></div>
    <div class="publication-teaser">How influential users respond when a platform permanently suspends them, and what that reveals about deplatforming as a moderation tool.</div>
  </div>
</div>

<details class="pub-earlier">
  <summary>Earlier work (human–AI conversation, online discussion quality)</summary>

  <div class="publication" id="pub-cikm">
    <img src="assets/images/publications/cikm2021_hybrid_chatbot.jpg" alt="Evaluating Human-AI Hybrid Conversational Systems" class="publication-image" />
    <div class="publication-content">
      <div class="publication-title">Evaluating Human-AI Hybrid Conversational Systems with Chatbot Message Suggestions</div>
      <div class="publication-authors"><strong>Zihan Gao</strong>, Jiepu Jiang</div>
      <div class="publication-venue"><a class="pill pill--published" href="https://dl.acm.org/doi/proceedings/10.1145/3459637" target="_blank" rel="noopener noreferrer">ACM CIKM 2021</a> <a class="pub-link" href="https://dl.acm.org/doi/epdf/10.1145/3459637.3482340" target="_blank" rel="noopener noreferrer">PDF</a></div>
    </div>
  </div>

  <div class="publication" id="pub-asist">
    <img src="assets/images/publications/asis2021_topic_characteristics.jpg" alt="Exploring How Topic Characteristics Influence Online Discussion Quality" class="publication-image" />
    <div class="publication-content">
      <div class="publication-title">Exploring How Topic Characteristics Influence Online Discussion Quality</div>
      <div class="publication-authors">Jieli Liu, <strong>Zihan Gao</strong>, Pengyi Zhang</div>
      <div class="publication-venue"><a class="pill pill--published" href="https://www.asist.org/am21/" target="_blank" rel="noopener noreferrer">ASIS&amp;T 2021</a> <a class="pub-link" href="assets/posters/poster_1.pdf" target="_blank" rel="noopener noreferrer">Poster</a></div>
    </div>
  </div>

</details>
