# Awesome AI for Daylight Prediction

**Papers · Code · Datasets · Metrics · Research Insights**

Daylight fields, annual indicators, glare, sensing, optical inputs, preferences, and control. Studies are organized by the quantity they predict and the information their workflows use.

[Web reader](index.html) · [Research synthesis](docs/research-brief.md) · [Study comparisons](docs/evidence.md) · [Data and metrics](docs/benchmarks.md) · [Paper notes](docs/papers.md) · [Code and data](docs/software.md) · [JSON](data/papers.json) · [CSV](data/papers.csv)

[![Chained multi-task prediction of daylight metrics](assets/figures/mtl-light-df-chain-2026-fig-02.png)](assets/figures/mtl-light-df-chain-2026-fig-02.png)

**Chained multi-task prediction of daylight metrics.** Room depth, window width and window height feed a staged regression chain, with earlier predicted metrics informing later stages.

Figure 2 · Gaoyang Liu et al. · [Paper](https://www.mdpi.com/2075-5309/16/10/2025) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**Research resources:** [Data and metrics](docs/benchmarks.md) · [Author code and implementations](docs/software.md) · [Source index](docs/by-source.md)

## Contents

- [News](#news)
- [Research Insights](#research-insights)
- [Papers](#papers)
  - [Reviews](#reviews)
  - [Spatial and annual daylight prediction](#spatial-and-annual-daylight-prediction)
  - [Sensing and spatiotemporal prediction](#sensing-and-spatiotemporal-prediction)
  - [Glare, preferences, and visual experience](#glare-preferences-and-visual-experience)
  - [Lighting and shading control](#lighting-and-shading-control)
  - [Design optimization and inverse problems](#design-optimization-and-inverse-problems)
  - [Geometry, materials, and spectra](#geometry-materials-and-spectra)
  - [Urban solar and shadow interfaces](#urban-solar-and-shadow-interfaces)
  - [Visual lighting and inverse-rendering interfaces](#visual-lighting-and-inverse-rendering-interfaces)
  - [Physical references and standards](#physical-references-and-standards)
  - [Selected classics](#selected-classics)

## Data and metrics

[Datasets and evaluation](docs/benchmarks.md) · [JSON](data/papers.json) · [CSV](data/papers.csv)

[![Metric-specific prediction against simulation](assets/figures/mtl-light-df-chain-2026-fig-09.png)](assets/figures/mtl-light-df-chain-2026-fig-09.png)

**Metric-specific prediction against simulation.** Four panels show fit and intervals for daylight depth, maximum, minimum and mean, with each prediction tied to its simulation reference.

Figure 9 · Gaoyang Liu et al. · [Paper](https://www.mdpi.com/2075-5309/16/10/2025) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)



## Code and data

[Author implementations and resources](docs/software.md) · [Source index](docs/by-source.md)

## News


- **2026-12-13:** Added 3 attributed paper figures connecting methods, results and evaluation.

- **2026-12-11 · Measurements and decisions:** Refined 20 comparisons of illuminance, glare, shading and design optimization. Simulation samples, HDR measurements, users, weather holdouts and control thresholds retain separate units and evaluation layers.

- **2026-12-11:** Added seven preprints on depth-aware and local emitters, adaptive lighting diagnosis, probabilistic sky forecasts, multimodal fusion, semantic light editing and measurement-anchored HDR. Seven insights connect radiometry, source identity and daylight decisions.

- **2026-12-10:** Added five studies on differentiable glare design, metric saliency, multi-exposure skies, joint sky/irradiance forecasts and agent-guided lighting/material fits. Five insights connect physical parameters, calibrated boundaries and shading decisions.

- **2026-12-10:** Added ten studies on analytical screening, constrained shading search, aperture geometry, lightwell placement, retrofit ranking and spectral calibration. Six new insights connect search budgets, feasibility and operational evaluation.

- **2026-12-10:** Added twelve studies on graph representations, field-calibrated design, visual classification, dynamic glare and spectral exposure. Six new insights connect geometry, feedback and occupant-oriented evaluation.

- **2026-12-10:** Added ten studies on reflector ranking, classroom Pareto classification, tiered envelope verification, louver decisions, embedded office dimming and thermal–lighting control. Six new insights connect simulation budgets, physical checks and measured operating outcomes.

- **2026-12-10:** Added ten studies connecting spatial HDR glare, climate/person holdouts, multimodal predictions, interval uncertainty and closed-loop shading. New comparisons distinguish scenes, time blocks, physical units and committed control outcomes.

- **2026-12-10 · Correlated targets and obstruction:** [MTL-Light](https://doi.org/10.3390/buildings16102025) connects DF statistics with out-of-fold chain features; [SegFormer DF](https://arxiv.org/abs/2610.33737) connects obstruction encoding and per-window fields with threshold-area evaluation.

## Research Insights

### 1. Geometry and space: make representations respond to explicit design changes

- **Geometry representations and window contributions.** Floorplan CNNs and GANs map layouts to daylight outputs. [MHF](https://doi.org/10.1016/j.enbuild.2026.117541) additionally encodes partition fields, while multi-window DA studies connect annual aggregation with window combinations. Geometry encoding and temporal aggregation determine different parts of the available information.

  Test new partitions, concave spaces, exterior obstructions, and window combinations separately. Then keep the hourly physical sequence fixed when studying annual compression. Organizing tests by edit type can locate generalization errors and guide input representations for design changes.

  [The SegFormer DF study](https://arxiv.org/abs/2610.33737) predicts each window's DF contribution and combines them before evaluating continuous DF, threshold area, and low-DF regions. Together with annual multi-window research, it motivates retaining a composable transport quantity before applying the task's indicator definition.

  Hold out source buildings and vary window combinations, balcony obstruction, and material inputs separately. Tracking how local errors enter area and room means can locate decision-sensitive regions. Threshold-focused sampling can then be compared with uniform sampling, retaining each region's room count and evaluation mask.


[![Trace feature contributions through the prediction chain](assets/figures/mtl-light-df-chain-2026-fig-13.png)](assets/figures/mtl-light-df-chain-2026-fig-13.png)

**Trace feature contributions through the prediction chain.** MTL-Light’s SHAP summaries progress from base geometry to preceding Mean, Min and Max predictions. Colors, contribution directions and stage identities trace information flow within the fitted model.

Figure 13 · Gaoyang Liu et al. · [Paper](https://www.mdpi.com/2075-5309/16/10/2025) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Graph structures, operators and source distances.** [CUGERLight](https://doi.org/10.1016/j.buildenv.2025.114141) encodes spaces, surfaces, glazing, and dihedral angles in a graph. MHF represents interior organization through partition fields. The representations provide different interfaces for geometric and optical information.

  Fix geometry, weather, and training budgets; ablate topology, angles, and materials separately, using whole-room holdouts. This can locate the benefit of each feature group. Evaluate equation residuals alongside illuminance to examine how representation priors interact with physical constraints.

  The [eCAADe surrogate](https://doi.org/10.52842/conf.ecaade.2026.1.381) compares homogeneous sensor grids and heterogeneous window/sensor graphs, independently tuning five operators. The [physical-embedding model](https://doi.org/10.1016/j.buildenv.2025.114141) incorporates surface relations. Fix rooms, DF labels and total tuning trials while crossing node semantics, relational features and operators; hold out rooms, rotations, scales and grid densities separately. Error and run variance reveal the test transformations under which geometric relations provide stable value.

  [RoomLight](https://arxiv.org/abs/2609.28300) represents HDR radiance with depth; [AEGIR](https://arxiv.org/abs/2606.28635) fits emitter extent and angular profiles. Both place sources in space, supporting comparisons near windows, below fixtures and deep inside rooms.

  Fix room geometry, materials and total emission while varying distance and area. Compare far-field maps, depth panoramas and area emitters through spatial illuminance, soft shadows, view luminance and parameter error. Representation choices then correspond to explicit design scales.


[![Build window-relative representations from world coordinates](assets/figures/dayann-workflow-2026-fig-04.png)](assets/figures/dayann-workflow-2026-fig-04.png)

**Build window-relative representations from world coordinates.** DayANN shifts the origin to the window centerline, retaining sample-point correspondence. The method then normalizes by room width and depth; coordinate definitions and geometric scale specify the input representation.

Figure 4 · Zeynep Keskin Tang et al. · [Paper](https://www.mdpi.com/2076-3417/16/6/2757) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Openings, occlusion and parameter sensitivity.** [Aperture-aware GLoD](https://doi.org/10.1016/j.buildenv.2026.115367) and geometry–material perturbation studies show how simulation labels respond to input details. Point-cloud-to-daylight workflows exhibit different error distributions for sDA, ASE, and local UDIa.

  Allocate modeling effort according to the contribution of windows, obstructions, and materials to the target output. Check both workplanes and viewing directions to align labels with deployment geometry. Recording reconstruction and surrogate errors separately can guide the next investment in geometry or modeling.

  The [ten-window comparison](https://doi.org/10.15627/jd.2026.29) fixes WWR while evaluating daylight, lighting energy and views. The [library study](https://doi.org/10.15627/jd.2026.33) connects lightwell placement with high windows and shelves. Hold glazing area, transmittance and weather constant while crossing aperture height, subdivision and depth. Evaluate deep zones, window zones and viewpoints separately, then test whether geometric surrogates capture distribution changes at equal area.

  [Metric Saliency](https://arxiv.org/abs/2607.21562) computes UGR and mean-luminance derivatives through one transport pipeline. Reflective hotspots and broad surfaces receive metric-specific rankings. Define perturbations through feasible material ranges, tolerances and units, then compare normalized derivatives, finite differences and Morris screening. Apply independent small changes to top-k parameters and score realized effects. Repeating across views/skies produces a metric–parameter–view table for allocating simulation and sensing effort.

[![Feature interactions linking geometry and outputs](assets/figures/mtl-light-df-chain-2026-fig-15.png)](assets/figures/mtl-light-df-chain-2026-fig-15.png)

**Feature interactions linking geometry and outputs.** SHAP interactions relate room depth, window geometry and earlier predicted metrics, supporting interpretation within the fitted model.

Figure 15 · Gaoyang Liu et al. · [Paper](https://www.mdpi.com/2075-5309/16/10/2025) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 2. Photometric interfaces: connect intermediate representations to building metrics

- **Radiance and chained information flows.** [RadioGS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/58cbe393b4254da8966780a40d023c0b-Abstract-Conference.html) constrains radiance and physical-rendering residuals; GLOW addresses moving near-field interreflection; LiMo recovers spatially and temporally varying HDR probes. These provide different paths from visual representations to environmental light fields.

  Fix geometry and materials, convert recovered fields into workplane lux and view-dependent DGP, and report image quality and photometric error separately. Perturb exposure, light-source motion, and bright tails to characterize their value for building tasks and locate calibration needs.

  [MTL-Light](https://doi.org/10.3390/buildings16102025) connects Mean, Min, Max, and DFdepth from the same field. Out-of-fold predictions form upstream training features, while trained-model outputs pass forward at test time. This interface exposes how global statistics help extreme and threshold-related targets and how upstream error propagates.

  With splits, inputs, and tuning fixed, compare independent targets, parallel outputs, and alternative chain orders, then perturb upstream predictions. Jointly tracking minima, continuous compliant depth, and design ranking could locate the value of shared information for a design decision.


[![Read variable associations by unit and target](assets/figures/mtl-light-df-chain-2026-fig-05.png)](assets/figures/mtl-light-df-chain-2026-fig-05.png)

**Read variable associations by unit and target.** The matrix retains room depth, window dimensions, and Mean, Min, Max and DFdepth. DF summary statistics use percent, while depth uses metres; read these associations alongside the prediction-chain inputs.

Figure 5 · Gaoyang Liu et al. · [Paper](https://www.mdpi.com/2075-5309/16/10/2025) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Controlled editing and semantic light sources.** [Artisan 3D](https://arxiv.org/abs/2612.14445) organizes patches, edges, bright spots and materials into four ambiguity groups. Tools, skills and per-view checks guide subsequent stages. A bright architectural surface can involve reflectance, direct light and reflections, each producing a testable editing response.

  Change lights, materials and occlusion separately at one location, retaining difference images and illuminance responses. Match tool/render budgets across planning, skills and fitting to connect semantic decisions to measurable lighting changes.

  [HoliLight](https://arxiv.org/abs/2612.02776) connects understanding, panorama generation and relighting through ASG parameters, with a nine-sphere rendering loss. A light can retain its identity across photos, panoramas and edited outputs.

  Change direction, intensity and activation in sequence at fixed materials/cameras. Track ASG parameters, integrated maps and work-plane illuminance. Split original panoramas before extracting crops, bringing edit consistency and data grouping into one protocol.

### 3. Observation and prediction: specify spectral, sky and temporal information together

- **Observation budgets and forecast horizons.** [Transformer and diffusion light-field recovery](https://doi.org/10.1016/j.buildenv.2024.112163) and Kriging–Markov methods estimate illuminance fields from sparse observations. Sensor locations, observation times, and forecast horizons each define a part of the available information.

  Match sensor counts, history length, and weather inputs when comparing spatial reconstruction and future prediction. Jointly record acquisition cost and end-to-end latency to support deployment choices. Vary sensor positions and room geometry to examine interactions between configuration and model.

  [FarSky](https://arxiv.org/abs/2608.11254) keeps co-located camera/irradiance records from each day within one subset. PVOT and METAS retain 60 and 28 test days. This preserves shared cloud-event identity and separates camera changes from weather changes.

  Add complete clear days alongside the original cloudy selection. Match ensemble size and horizon, then evaluate calibration, ramp detection and shading actions. Event-level outcomes connect forecasting choices with deployment conditions.

  [SolCloudLLM](https://arxiv.org/abs/2609.11135) predicts GHI at 2-min steps on SIRTA and PV at 1-min steps on SKIPP’D. Its 16/32/64 steps therefore imply different minutes and physical targets.

  Fix actual lead time, history and backbone budgets before comparing fusion across clear, cloudy and ramp conditions. Feed GHI forecasts into one daylight model and record illuminance, glare violations and execution delays, connecting external observations to indoor actions.

- **Spectra, measurement planes and viewing directions.** The [spatial–spectral sensing instrument](https://doi.org/10.1016/j.buildenv.2026.114364) provides synchronized HDR and spectral observations. Nighttime m-EDI mapping uses spectrally weighted illuminance, while vertical-illuminance ANFIS estimates an outdoor façade quantity. Input and output units determine data alignment.

  For joint models, fix measurement plane, viewing direction, period, and spectral weighting. Evaluate visual illuminance, radiation, and spectral stimulation separately to organize shared information across tasks. Synchronized observations also provide an interface for cross-sensor calibration.

  An [18-participant office experiment](https://doi.org/10.1016/j.jobe.2026.116225) examines horizontal illuminance for paper tasks and vertical illuminance for VDT tasks separately. Glazing-spectrum work adds spectral differences and sCDA targets. Measurement plane, visual task, and spectral weighting jointly describe the lighting condition.

  Compare glazing spectra at matched photopic illuminance, and report viewing direction and timing using CIE measurement definitions. This can examine interactions between visual and spectral stimulation. Independent task performance and participant feedback can connect these differences with space-use evaluation.

  [Eight representative window spectra](https://doi.org/10.1016/j.buildenv.2026.114708) compare annual color/M/P responses at matched spectral-average visible transmittance. [Sapporo exposure modeling](https://doi.org/10.1016/j.buildenv.2026.115046) adds gaze, depth, season and weather, while the [pupil experiment](https://doi.org/10.1016/j.buildenv.2026.114469) controls luminance and mel-EDI. Connect spectra, spatial transport and activity-related gaze; report workplane daylight, eye-level m-EDI, duration and color quality separately, with paired pupil and subjective measurements for physiological evaluation.


[![Check illuminance, temperature and humidity along the measurement timeline](assets/figures/classroom-pareto-mlp-2026-fig-06.png)](assets/figures/classroom-pareto-mlp-2026-fig-06.png)

**Check illuminance, temperature and humidity along the measurement timeline.** Measured and simulated results retain lux, degrees Celsius and relative-humidity percentages on a shared timeline. Compare each physical quantity separately to connect label provenance, calibration error and surrogate evaluation.

Figure 6 · Jin Yan et al. · [Paper](https://www.mdpi.com/2075-5309/16/8/1566) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **High-risk events and HDR calibration.** The [XGBoost reflected-glare surrogate](https://doi.org/10.1016/j.buildenv.2026.114621) estimates DGP rapidly. Related review work organizes validation questions around geometry, reflection, and human perception. Low solar elevations and large reflection solid angles define concrete stress scenarios.

  Within these scenarios, record missed threshold events, false alarms, and independent perceptual outcomes. Use SHAP to propose candidate façade changes, then simulate the modified geometry. This tests how feature contributions relate to actual improvements.

  [Sports-hall calibration](https://doi.org/10.15627/jd.2026.23) adjusts channel boundaries and factors, achieving vertical-illuminance errors from −0.4% to +1.5%. Connect this interface to glazing spectra and eye-level exposure. Hold out luminaires and points under electric lighting, then add daylight mixtures, transmission spectra and gaze. Retain separate illuminance, spectral, CS and m-EDI errors at each stage to define calibration scope and surrogate targets.

  [UniHDR](https://arxiv.org/abs/2611.40149) anchors linear measurements in unclipped pixels and separately scores highlight energy, quantiles and spatial placement. Rendered spheres connect reconstructed radiance with its lighting effect.

  Fix response curves, exposure and noise while crossing anchoring and highlight generation; add absolute photometric references inside a room. Report measured-region drift, highlight energy, sun direction and illuminance error to trace HDR reconstruction into glare/daylight calculations.

- **Multimodal labels and sky boundaries.** The [rural-hospital study](https://doi.org/10.1016/j.buildenv.2026.114663) compares six model families on 529 responses: visual LightGBM accuracy is 81% and thermal RF accuracy 62%. This supplies a concrete starting point for multi-task comparisons under one sensor configuration. Fix people, periods, spaces and tuning trials while adding illuminance, geometry and multi-domain information. Evaluate task-specific Macro-F1, calibration and coverage. Fold-contained feature selection and retained question identities connect acquisition cost with each subjective target.

  [Icarus](https://arxiv.org/abs/2603.05758) jointly generates exposure brackets before fusion;512² maps give an approximately 0.5°solar disk explicit spatial support. Match sun position, cloud conditions and exposure calibration across single-map models, bracket models and measured HDR skies in one room. Score solar-disk energy, integrated light, direction and indoor illuminance/glare while sweeping resolution, fusion and samples. Hold out clear, occluded-sun and overcast conditions to test how generated boundaries affect building-performance rankings.

  [FarSky](https://arxiv.org/abs/2608.11254) supplies future sky/irradiance samples; [RoomLight](https://arxiv.org/abs/2609.28300) and [HoliLight](https://arxiv.org/abs/2612.02776) supply spatial or semantic light interfaces. Combine weather, window transport, indoor distribution and shading actions for one room.

  Match horizon, path budgets and actuation delay, then score illuminance compliance, glare violations, action frequency and distribution uncertainty by complete weather event. Forecast errors and realized actions jointly reveal the value of observations, representations and control policies.

### 4. Evaluation and physical checks: retain metrics, people and actual outcomes

- **Operation order and staged verification.** [Daylight coefficients](https://doi.org/10.1177/096032718301500201) map sky luminance to illuminance. All-sky models define weather boundaries, while DAYSIM and the five-phase method address temporal behavior and direct sunlight. Multi-window DA additionally involves thresholding and annual aggregation.

  Use the same hourly physical sequence to compare combining windows before aggregation with combining already aggregated single-window results. This quantifies information retained by compression. Stratifying combination errors by orientation and weather can guide annual surrogate targets.

  [MOBO-Envelope](https://doi.org/10.1016/j.buildenv.2026.115340) links analytical search, standards-grade calculation and external simulators, checking all789 Pareto designs. Separate correlations with ASE and saturated sDA support separate calibration of overexposure and daylight sufficiency. A budget sweep could track hypervolume, feasibility and ranking changes before and after physics verification, with additional checks near sDA and ASE thresholds. The resulting curves connect computational savings with retained selection gains.


[![Compare baselines through consistently oriented metrics](assets/figures/mtl-light-df-chain-2026-fig-08.png)](assets/figures/mtl-light-df-chain-2026-fig-08.png)

**Compare baselines through consistently oriented metrics.** Four radars compare NeuralNetTorch, LightGBM and XGBoost for DFdepth, Max, Min and Mean. Normalized radial values increase with performance; retain original error directions and target units in the comparison.

Figure 8 · Gaoyang Liu et al. · [Paper](https://www.mdpi.com/2075-5309/16/10/2025) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Glare, virtual experience and mitigation.** The [coordinate-conditioned HDR model](https://doi.org/10.1016/j.solener.2026.115035) derives location-specific DGP from eye-level HDR and Evalglare. The [facial-feedback controller](https://doi.org/10.1051/e3sconf/202675704003) links perceived discomfort to blind actions and checks the final state through human judgment. One supplies a physical reference quantity, the other observes people and actions during control.

  Save HDR, view direction, feedback, blind state and timestamps in each scene. Measure DGP event detection, discomfort classification and glare-removal success separately. Hold out entire scenes and match waiting/action budgets to compare location encoding, perceptual information and feedback rounds through final user outcomes.

  [Dual-aspect classroom VR](https://doi.org/10.1016/j.enbuild.2026.117249) controls window/view combinations. The [sun-in-view experiment](https://doi.org/10.1016/j.enbuild.2026.118099) crosses two light and two thermal conditions with concurrent questionnaires and physiology. Screen window arrangements in VR, then compare full-scale exposures at matched views/tasks. Retain display calibration, eye-level spectra, solar angle and thermal state. Score satisfaction, glare and annual daylight separately to trace geometry through exposure to experience.

  [Differentiable UGR](https://arxiv.org/abs/2607.04796) smooths glare-source boundaries and retains background luminance in the gradient; neutral emitter masks supply a color-preserving control interface. Match observer positions and total light output while sweeping roughness, glass boundaries and mask freedom. Plot UGR, task-plane illuminance, background luminance and color jointly. Re-evaluate under new skies and observer positions through feasible fractions and worst-view outcomes to connect optimization with usable lighting.

- **Aggregate rankings and factual revision.** The [drawing-hall retrofit](https://doi.org/10.15627/jd.2026.43) ranks C9 first across 45 weight settings, with ASE exposure above 10% in all nine alternatives. The [fixed-shading study](https://doi.org/10.15627/jd.2026.30) exposes joint glazing/geometry feasibility. Report raw physical metrics, a threshold-feasible set and rankings within that set. Resample weather, occupancy and weights to expose improvement magnitude, compliance conditions and selection stability together.

  [AIR](https://arxiv.org/abs/2612.08726) uses agent-supplied material facts/light positions and physical parameter fits with uncertainty. Four rooms,132 training images per room and 18 held-out views define explicit comparison units. Match geometry, exposure and agent budgets; add uniform regions, material facts and review progressively. Retain fact revisions and fitted intervals. Three new lighting setups can jointly test brightness scale, materials and shadows before expanding to repeated runs and measured rooms.


[![Check spatial differences alongside error-aggregation definitions](assets/figures/dayann-workflow-2026-fig-09.png)](assets/figures/dayann-workflow-2026-fig-09.png)

**Check spatial differences alongside error-aggregation definitions.** DayANN’s illustrated high-error case pairs simulation, prediction and a difference field. The original MAE label, signed grid values and room means remain visible; align difference direction, absolute-value aggregation and spatial patterns.

Figure 9 · Zeynep Keskin Tang et al. · [Paper](https://www.mdpi.com/2076-3417/16/6/2757) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 5. Design and optimization: compare choices under a common high-fidelity budget

- **Candidate ranking and design benefits.** [DPPT](https://doi.org/10.1016/j.jobe.2025.113496), daylight PINNs, and inverse window-design models connect fast prediction with design search. The selected design and its threshold compliance are the operational outputs, making errors near thresholds consequential for filtering and ranking.

  Independently simulate surrogate-selected candidates and record compliance, ranking stability, and threshold reversals. Compare these with mean illuminance error and SSIM to identify improvements that matter for design. Allocating additional simulation to borderline candidates provides a concrete search strategy to test.

  The [heritage-reflector study](https://doi.org/10.1177/17442591261483172) evaluates Spearman correlation and Recall@TopK and confirms both top-ranked and random candidates with simulations. The [classroom MLP](https://doi.org/10.3390/buildings16081566) converts the design pool into Pareto classes. Both make the next simulation batch a learning target. A useful experiment would compare regression ranking, Pareto classification and active sampling under equal label budgets, measuring positive recall, verified selection gain and simulator calls per feasible improvement.


[![Read fine-grid distributions alongside room summaries](assets/figures/dayann-workflow-2026-fig-13.png)](assets/figures/dayann-workflow-2026-fig-13.png)

**Read fine-grid distributions alongside room summaries.** DayANN shows simulated UDI, predicted UDI and an error field on a 0.1 m grid. Room means and their difference appear separately; record spatial errors, color scales and room-level aggregates independently.

Figure 13 · Zeynep Keskin Tang et al. · [Paper](https://www.mdpi.com/2076-3417/16/6/2757) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Prototype coverage and geometric transfer.** The [urban façade–room study](https://doi.org/10.1016/j.buildenv.2026.114971) maps 100 Catania archetypes to approximately 29,000 façades; the BIM–GIS SBI-AM approach supplies an early-design daylight surrogate. Archetypes, mapped assets, and actual rooms form distinct statistical levels.

  Sample real rooms in held-out neighborhoods and stratify checks by orientation, obstruction, and window configuration. This can measure expansion into new environments. Assigning validation effort to rare forms and heavily obstructed settings can improve the representativeness of the archetype library.

  [Greenhouse-to-mall transfer](https://doi.org/10.1016/j.energy.2026.141159) reports changes in target sample requirements and scratch-training error; the [Egyptian office study](https://doi.org/10.1016/j.buildenv.2026.114614) chooses regressors by performance target. A combined protocol would allocate equal target labels to shared networks, task-specific models, output-layer tuning and full fine-tuning, holding out atrium layouts, glazing ratios and climates. Per-task error and verified design gains would identify the scale at which shared information helps.


[![Specify the design space through explicit geometric parameters](assets/figures/classroom-pareto-mlp-2026-fig-05.png)](assets/figures/classroom-pareto-mlp-2026-fig-05.png)

**Specify the design space through explicit geometric parameters.** Axonometric and plan panels identify classroom, window, side-wall and glazing-setback parameters. Use shared parameter ranges and material conditions to connect predicted changes to explicit design edits.

Figure 5 · Jin Yan et al. · [Paper](https://www.mdpi.com/2075-5309/16/8/1566) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Constraints, feasible regions and penalties.** In the [tree-allocation study](https://doi.org/10.15627/jd.2026.35), ANN targets are UTCI and radiation, while UDI and green view enter as constraints; thermal and radiation cases use a summer period. Three columns for predicted quantities, checked constraints and final verified outcomes can connect outdoor shade, annual indoor daylight and view requirements. Independent groups for species, leaf seasons and skies could measure feasibility and seasonal gains, clarifying how tree counts, locations and building forms jointly affect design choices.

  [Curved-fin optimization](https://doi.org/10.15627/jd.2026.36) couples five control points with graded NSGA-II penalties. [Kathmandu enumeration](https://doi.org/10.15627/jd.2026.18) retains sixteen of 33 nondominated designs after a daylight constraint. Fix geometry and physical-evaluation budgets across uniform penalties, graded penalties, feasibility-first selection and constraint surrogates. Report first-feasible cost, feasible fraction, front coverage and cross-weather retention to connect search efficiency with engineering utility.

- **Coupled parameters and analytic screening.** The [station study](https://doi.org/10.1016/j.enbuild.2026.117928) separates 551 surveyed buildings, five calibration sites and ten optimization parameters. [School-form modeling](https://doi.org/10.1016/j.enbuild.2026.117501) links rows, stories and classrooms to multiple objectives, while the [urban/facade model](https://doi.org/10.1016/j.buildenv.2026.115010) exposes obstruction context. Compare independent and coupled sampling at equal budgets, hold out complete spaces, and resimulate selected designs for UDI, thermal comfort and energy. Include field-calibration effort to quantify transfer cost.

  The [rectangular-window study](https://doi.org/10.15627/jd.2026.37) enumerates 48905 states and sends 295 candidates to Radiance, separating coverage from detailed evaluation. Give analytical screening, learned ranking and their cascade identical aperture parameters, materials, skies and simulator-call budgets. Optimum recall, calls to the first compliant design and resimulated quality reveal how a surrogate contributes to design search.


[![Use surveyed parameter distributions to organize sampling ranges](assets/figures/classroom-pareto-mlp-2026-fig-03.png)](assets/figures/classroom-pareto-mlp-2026-fig-03.png)

**Use surveyed parameter distributions to organize sampling ranges.** Surveyed classroom boxplots retain parameter symbols, quartiles, means, medians and the 1.5 IQR legend. When mapping observed ranges into parametric designs, count surveyed classrooms and derived simulation samples separately.

Figure 3 · Jin Yan et al. · [Paper](https://www.mdpi.com/2075-5309/16/8/1566) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 6. Preferences and control: define benefits by people, actions and time

- **Thresholds, robust intervals and field cadence.** [SolarLab](https://doi.org/10.1016/j.energy.2026.141903) yields different model choices for full-range regression and dimming decisions near 500 lux. Multi-point records over three years also show differences between window-side and corridor-side locations.

  Report compliance and action errors by zone, sensor location, and threshold band. Track both dimming-error directions to connect statistical error with control consequences. These strata can then guide model routing or zone-specific control experiments.

  The [diffuse-illuminance study](https://doi.org/10.15627/jd.2026.40) reports coverage and semi-width alongside point error. Removing zenith luminance changes these dimensions differently. The [Radiance transport](https://doi.org/10.1145/192161.192286) supplies a sky/aperture-to-interior interface.

  Calibrate transport with synchronized outdoor/indoor measurements, then propagate sky, optical and surrogate-residual uncertainty. Compare point, quantile and interval-triggered policies through workplane compliance, switching and electricity. Record lux versus klux and semi-width versus full width so each action carries explicit units and risk budgets.

  The [embedded office ANN](https://doi.org/10.1038/s41598-026-58858-4) combines60-second feedback, a500lx minimum and four months of operation. A practical evaluation can track low-illuminance minutes, excess-light distributions, dimming changes, occupied periods and metered lighting energy together. Varying feedback interval and sensor placement would reveal effects on compliance and stability. Separate groups for random model splits, complete-day holdouts and field operation would show how fitted accuracy translates into operating gains.

- **Occupant feedback and transfer levels.** The [HDR paired-preference study](https://doi.org/10.1016/j.buildenv.2025.113761) includes four participants. Shading-intervention learning builds 4860 profiles, primarily from simulation, and includes a field pilot with one resident. Profiles, operations, and independent participants supply information at different levels.

  Hold out people and complete dates, and jointly record operations, sustained experience, and satisfaction. This can characterize the settings in which personalized rules work. Evaluate simulated profiles and field observations separately to plan coverage for additional participant studies.

  The [three-country glare experiment](https://doi.org/10.1016/j.enbuild.2026.117470) observes within-day trends and differences between locations. Personal vertical-illuminance thresholds in shared offices also vary with viewing direction and time. Temporal, spatial, and shared-use context therefore provide concrete preference-model inputs.

  Hold out participants, complete dates, and neighboring-occupant combinations. Label immediate operations, delayed operations, and satisfaction separately to characterize dynamic thresholds. Comparing static rules with context-aware models can quantify personalization benefits and interaction costs.

  [Classroom surrogates](https://doi.org/10.1061/JAEIED.AEENG-2272) hold out climates,[gymnasium comfort models](https://doi.org/10.1177/1420326X261490703) hold out people, and the [person–luminaire graph](https://doi.org/10.1371/journal.pone.0358774) restricts sequence windows to contiguous splits. These test weather, individual and temporal changes with explicit experimental units.

  Retain geometry, scene, date, person and climate identifiers. Apply progressively broader holdouts and report errors, threshold events and transfer loss at each level. Then allocate sampling to the largest changes, quantifying how additional weather, geometry or human data expands task coverage.

- **Multitask sharing and complete benefit panels.** White-box louver studies evaluate window heat transfer and add indicative daylight screening. The [PV-louver VR study](https://doi.org/10.1016/j.jobe.2026.115883) uses a choice experiment to select designs under performance constraints. Physical models and user choices connect energy and experience objectives.

  Fix the energy baseline, daylight-validation fidelity, and human-intervention conditions. Track physical performance, preferences, and measured electricity at successive stages to connect design with use. Paired outcomes for the same resident and period can clarify joint benefits.

  [CM-MTAN](https://doi.org/10.1016/j.buildenv.2026.114603) combines layouts, text, numbers and topology for UDI, PMV, EUI and carbon. The [multi-branch CNN–LSTM](https://doi.org/10.1016/j.buildenv.2026.114378) jointly represents temperature, humidity and illuminance histories. Sharing can therefore be decomposed by modality, task and time.

  Fix building/climate splits and compare single tasks, parallel sharing, task attention and chains. Track target errors and gradient relations. Then perturb glazing ratio, obstruction and materials and rerun physical simulation to check response directions and candidate rankings, connecting explanations with actionable design comparisons.

  [Modular SVR lighting](https://doi.org/10.1145/3798095) compares predicted open-loop and sensed closed-loop operation through lighting demand and retrofit cost.[Nizwa optimization](https://doi.org/10.3389/fbuil.2026.1991078) retains point-in-time DGP and annual UDI/cDA changes. Both expose concrete choices across objectives.

  Keep Pareto candidates and resimulation results during design; track illuminance compliance, glare, electricity, overrides and calibration during use. Share baselines and occupancy periods, present performance changes separately from economic assumptions, and allocate budgets among sensing, surrogates and spatial intervention.

- **Fixed predictors, stimulus timing and control chains.** The [kinetic-louver study](https://doi.org/10.15627/jd.2026.20) shares an ANN interface across four policies, producing distinct daylight, glare and annual-energy outcomes. The [three-state DQN](https://doi.org/10.1038/s41598-026-67633-4) provides a discrete interface with adjustable energy–glare weights. A direct experiment would fix weather, geometry, predictor and actions, then vary policy and reward weight. A joint panel of sDA, glare-violation duration, actions and electricity, followed by complete-city holdouts, would show how decisions transfer.

  The [dynamic-glare EEG study](https://doi.org/10.1016/j.enbuild.2026.118222) analyzes 14 stimuli, ten participants and 1896 recorded minutes for intensity, duration, rate and shading behavior. The [multimedia-classroom study](https://doi.org/10.1016/j.buildenv.2026.115154) retains task, time and illuminance variation. Hold out complete sessions and people across instantaneous light, rates, exposure history and physiology. Along the behavioral timeline, report calibration, false alarms, lead time and action count. A fixed-controller test can then connect discomfort recognition with actuation value.

  [Biomimetic membranes](https://doi.org/10.15627/jd.2026.46) map local solar exposure to apertures and evaluate eighteen view/date/time conditions. [Morning-classroom shading](https://doi.org/10.15627/jd.2026.34) supplies schedule-specific design combinations. Extend both into a shared annual sequence with matched materials, aperture bounds and sensing budgets. Compare fixed, rule-based and learned strategies using residual glare, actions, delay and lighting load along the timeline to study operational value.

  [Joint sky/clear-sky-index diffusion](https://arxiv.org/abs/2610.21795) uses eight historical frames for 16-minute forecasts, sharing information between generated skies and irradiance. List cameras, solar geometry and measured irradiance as separate input resources. Compare joint heads and two-stage regression under matched contracts; score whole-day, cross-year, cloud-condition and ramp-event errors with interval coverage. Give identical forecast ensembles to one shading controller and record illuminance, glare, latency and action counts to connect probabilistic forecasts with control outcomes.

## Papers

### Reviews

- **[2026-11] [Urban form determines the paths that solar radiation reaches and distributes within cities: A systematic review](https://doi.org/10.1016/j.scs.2026.108020)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.108020)

  A goal-mechanism-method framework connects form metrics to obstruction, sky visibility, orientation, reflections, and dynamic adjustment at receiving surfaces.

- **[2026-02-15] [Technologies, conflicts, and advancements in multi-objective optimization of thermal – daylight coupling and building energy consumption for flat skylights: A review](https://doi.org/10.1016/j.enbuild.2025.116926)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116926)

  The review connects skylight materials, conflicting thermal and daylight goals, and multi-objective optimization, including dynamic conditions and human feedback.

- **[2026-01-15] [Multi-objective optimization of daylighting systems for energy efficiency and thermal-visual comfort in buildings: a review](https://doi.org/10.1016/j.buildenv.2025.113921)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113921)

  Bibliometric and narrative synthesis connects system types with performance metrics, optimizers, and computation tools.

- **[2026-01-01] [Reflected solar glare from building facades: A critical review of assessment methodologies](https://doi.org/10.1016/j.buildenv.2025.113902)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113902)

  The review connects measurement, simulation, and combined approaches, emphasizing perceptual indicators and validation data.

- **[2025-03] [The impact of urban morphology on sunlight availability at urban and neighborhood scales: A systematic review](https://doi.org/10.1016/j.scs.2025.106194)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2025.106194)

  The review organizes morphology, daylight and solar availability, climate, trees, and validation practices.

- **[2023-10] [A review and guide on selecting and optimizing machine learning algorithms for daylight prediction](https://doi.org/10.1016/j.buildenv.2023.110822)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2023.110822)

  The guide connects 36 representative algorithm groups with prediction tasks, model construction, and optimization.

- **[2023-04] [How can a daylighting and user-oriented control system be configured? A state-of-the-art critical review](https://doi.org/10.1016/j.jobe.2022.105704)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2022.105704)

  The review connects spatial conditions, sensors, control strategies, preferences, interaction, and behavioral uncertainty, including Bayesian approaches.

- **[2020-05] [A review on machine learning algorithms to predict daylighting inside buildings](https://doi.org/10.1016/j.solener.2020.03.104)** · *Solar Energy*

  [Paper](https://doi.org/10.1016/j.solener.2020.03.104)

  Twenty-seven studies are organized by prediction scope, algorithms, data source and scale, temporal resolution, and metrics.

- **[2013-11-25] [Measuring and using light in the melanopsin age](https://doi.org/10.1016/j.tins.2013.10.004)** · *Trends in Neurosciences*

  [Paper](https://doi.org/10.1016/j.tins.2013.10.004)

  The review connects ipRGC, rod, and cone contributions with measurement strategies and architectural-lighting applications.

- **[2010-07] [A review of daylight illuminance determinations and energy implications](https://doi.org/10.1016/j.apenergy.2010.03.004)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2010.03.004)

  The review connects measurement, sky-dependent estimation, and daylight-linked lighting control with energy evaluation.

### Spatial and annual daylight prediction

- **[2026-10-24] [A SegFormer-based model for spatial Daylight Factor prediction with comprehensive obstruction encoding and regulatory validation](https://arxiv.org/abs/2610.33737)** · *arXiv*

  [Paper](https://arxiv.org/abs/2610.33737) · [PDF](https://arxiv.org/pdf/2610.33737v1)

  SegFormer combines a room mask with horizon and zenith obstruction angles, predicts per-window DF contributions, and combines them before field and threshold-region evaluation.

- **[2026-08-28] [Overcoming Computational Limits in Classroom Lighting Design through Machine Learning–Based Prediction](https://doi.org/10.1061/JAEIED.AEENG-2272)** · *Journal of Architectural Engineering*

  [Paper](https://doi.org/10.1061/JAEIED.AEENG-2272)

  Uses machine-learning surrogates for classroom daylight and energy performance, with leave-one-climate-out validation to evaluate transfer for early multi-objective design.

- **[2026-08] [Generalizable annual daylighting performance prediction: Algorithm model for combining DA from individual windows](https://doi.org/10.1016/j.enbuild.2026.117687)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117687)

  An MLP predicts single-window DA. Morning and afternoon components feed a gradient-boosted approximation of multi-window DA.

  Single-window DA, morning/afternoon components and multi-window combinations define distinct outputs. A common hourly reference supports tests of combination approximations and thresholding, grouped by symmetric/L-shaped rooms, climate and time settings.

- **[2026-07] [Generalizable annual daylighting performance prediction: Unified-field encoding for partitioned interiors](https://doi.org/10.1016/j.enbuild.2026.117541)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117541)

  Three geometry-aligned physical-field channels and three semantic-mask channels condition a cGAN, expressing partition-related obstruction and reflection.

  The current task uses Guangzhou climate and unobstructed exteriors. Three physical-field and three semantic-mask channels provide separate encodings. Fixed layout splits support additional exterior-obstruction, shading and climate tests using DA-field and occluded-region errors.

- **[2026-06-25] [Multi-indicator performance prediction in residential buildings: A multimodal fusion method based on cross-attention](https://doi.org/10.1016/j.buildenv.2026.114603)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114603)

  Images, text, numeric attributes and topology alternate as queries over other modalities; task-level attention jointly predicts UDI, PMV, EUI and operational carbon.

- **[2026-05-20] [MTL-Light: An Explainable Chained Multi-Task Learning Framework for Rapid Daylighting Performance Prediction in Office Units](https://www.mdpi.com/2075-5309/16/10/2025)** · *Buildings*

  [Paper](https://www.mdpi.com/2075-5309/16/10/2025)

  A chain predicts Mean, Min, Max, and DFdepth from 384 factorial office simulations, passing out-of-fold predictions forward and using SHAP for geometric and chain features.


[![Connect simulation, chained learning and model interpretation](assets/figures/mtl-light-df-chain-2026-fig-01.png)](assets/figures/mtl-light-df-chain-2026-fig-01.png)

**Connect simulation, chained learning and model interpretation.** MTL-Light connects parametric daylight simulation, multiple DF targets and SHAP interpretation. The workflow separates data construction, model comparison and feature interaction, linking labels, predictions and design variables.

Figure 1 · Gaoyang Liu et al. · [Paper](https://www.mdpi.com/2075-5309/16/10/2025) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-04] [A Non-Invasive stacked ensemble framework with shadow correction for Cost-Effective daylight illuminance prediction in buildings](https://doi.org/10.1016/j.enbuild.2026.117116)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117116)

  A Bayesian-optimized stacking predictor is separated from a BIC-guided partitioned shadow-correction module that adapts to obstruction ratios.

  Base stacking and BIC-guided regional shadow correction receive separate evaluations; training-data origin and deployment sensing requirements are recorded independently. A fixed predictor supports obstruction and correction-information tests through regional error, calibration cost and new-setting performance.

- **[2026-03-13] [Machine Learning for Daylight Performance Prediction](https://doi.org/10.3390/app16062757)** · *Applied Sciences*

  [Paper](https://doi.org/10.3390/app16062757)

  Grasshopper parameters, simulation data exchange, a feed-forward network, and SHAP form an iterative design workflow.

  Side-lit offices within a bounded geometry range define the design task. Five-fold results accompany room-level split definitions. Fixed simulation/training budgets support geometry-type, exterior-obstruction and climate comparisons, with sensor-point and room units recorded separately.


[![Connect parametric models and daylight surrogates in a feedback loop](assets/figures/dayann-workflow-2026-fig-02.png)](assets/figures/dayann-workflow-2026-fig-02.png)

**Connect parametric models and daylight surrogates in a feedback loop.** DayANN connects Grasshopper/Climate Studio modeling, a simulation database, five-fold training and interpretation. The 288 count denotes simulation scenarios; track scenarios, analysis points and source rooms separately.

Figure 2 · Zeynep Keskin Tang et al. · [Paper](https://www.mdpi.com/2076-3417/16/6/2757) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-02] [Physical embedding on building surface spatial relationships shows better performance in graph-based daylight prediction](https://doi.org/10.1016/j.buildenv.2025.114141)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114141)

  CUGERLight organizes spaces, surfaces, and glazing as a hierarchy and uses dihedral-angle propagation features with edge-enhanced graph convolution. Labels come from Honeybee-Radiance.

  Radiance simulations of 1,764 parametric office buildings supply labels; space–surface–glass graphs and dihedral angles supply geometry. Matched data and capacity support relation, angle and material-feature ablations, followed by geometry/climate transfer.

- **[2026] [Graph Representation and Operator Sensitivity in GNN-based Daylight Prediction](https://research.tudelft.nl/en/publications/graph-representation-and-operator-sensitivity-in-gnn-based-daylig/)** · *eCAADe 2026*

  [Paper](https://research.tudelft.nl/en/publications/graph-representation-and-operator-sensitivity-in-gnn-based-daylig/)

  Homogeneous sensor-grid graphs are compared with heterogeneous window/sensor graphs. Relational-feature ablations precede independent tuning of five message-passing operators and tests of rotation and uniform scaling.

- **[2025-10] [Daylighting performance prediction tool for early design stages using machine learning](https://doi.org/10.1016/j.jobe.2025.113496)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2025.113496)

  An ANN uses 367,254 simulations with latitude, clearness index, room, and window inputs for early-design prediction and recommendations.

- **[2025-04] [Utilizing physics-informed neural networks to advance daylighting simulations in buildings](https://doi.org/10.1016/j.jobe.2024.111726)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2024.111726)

  RTE and diffusion formulations guide PINN models, with HPC Bayesian tuning and a proposed 3D modeling interface.

- **[2024-11] [Daylighting performance prediction model for linear layouts of teaching building clusters utilizing deep learning](https://doi.org/10.1016/j.scs.2024.105821)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2024.105821)

  An autoencoder compresses cluster plans into features for ANN prediction, representing mutual obstruction between buildings.

- **[2024-02] [A predictive model for daylight performance based on multimodal generative adversarial networks at the early design stage](https://doi.org/10.1016/j.enbuild.2023.113876)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2023.113876)

  Plan and elevation images encode geometry while vectors supply materials, sun, and sky for a multimodal GAN with fusion and reinforcement modules.

- **[2022-07] [Machine learning-based real-time daylight analysis in buildings](https://doi.org/10.1016/j.jobe.2022.104374)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2022.104374)

  ANN learns DIVA-derived insufficient, supplementary, autonomous, and excessive UDI components for rapid design analysis.

- **[2021-12] [Predictive models for daylight performance of general floorplans based on CNN and GAN: A proof-of-concept study](https://doi.org/10.1016/j.buildenv.2021.108346)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2021.108346)

  ResNet predicts static and annual indicators while pix2pix predicts illuminance maps from floorplan images, extending parameter-only room representations.

- **[2021-08] [Developing a parametric morphable annual daylight prediction model with improved generalization capability for the early stages of office building design](https://doi.org/10.1016/j.buildenv.2021.107932)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2021.107932)

  A parameterized prototype, weather variables, feature engineering, and hyperparameter tuning extend an ANN across adjustable design variables.

### Sensing and spatiotemporal prediction

- **[2026-09-30] [Comparative analysis of machine learning techniques for workplane illuminance estimation and photosensor placement assessment in DLCs](https://doi.org/10.1016/j.energy.2026.141903)** · *Energy*

  [Paper](https://doi.org/10.1016/j.energy.2026.141903)

  Eight months of five-minute observations compare seven models and two ceiling-sensor positions. XGBoost leads overall regression while KNN performs better near the 500-lux dimming threshold.

  Eight months of five-minute SolarLab data compare seven models and two ceiling sensors. Full-range regression, the 300–1000 lux control range and 500 lux threshold decisions receive separate scores, including dimming-error direction and sensor location.

- **[2026-09-25] [Graph attention spatio-temporal graph neural network based human–light interaction modeling for indoor lighting environments](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0358774)** · *PLOS One*

  [Paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0358774)

  Heterogeneous graph attention and adaptive temporal attention encode positions, behavior and luminaire states to predict sensor-observed lighting response.

- **[2026-07] [Multi-point indoor illuminance prediction using hybrid LSTM-XGBoost for daylight-responsive lighting control](https://doi.org/10.1016/j.enbuild.2026.117579)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117579)

  Five models use 340,312 observations across three years. Hybrid LSTM-XGBoost leads near the window, while standalone XGBoost leads near the corridor.

  Three years of 340,312 measurements use chronological splits. Five models receive separate window-side and corridor-side evaluations. Fixed horizons and locations support seasonal, weather, sensor-drift and new-building tests with location-specific errors.

- **[2026-05-15] [High dynamic range imaging for visual comfort prediction in building entryways using luminance mapping and deep regression modeling](https://doi.org/10.1016/j.jobe.2026.116224)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.116224)

  Eight designs produce 288 fisheye HDR images; radial-basis interpolation expands annual training material for regression over view, position, and time.

  Eight entryway designs produce 288 fisheye HDR images, with radial-basis interpolation for annual augmentation. Original-image, time and design holdouts can be separated. The 21 cd/m² RMSE compares measured HDR with Radiance luminance; learned predictions receive separate metrics.

- **[2026-05] [Daylight-linked lighting control sensing: Real-time prediction of daylight illuminance distribution using non-intrusive image](https://doi.org/10.1016/j.jobe.2026.116166)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.116166)

  A CNN-MLP combines window-image features with space and time variables using 17,344 field samples from eleven days, day-wise holdout, and a separate new day.

  The 17,344 samples come from 11 field days; day-held-out and independent-new-day tests remain separate. Weather-day and room grouping retain negative R2 under overcast holdout, alongside threshold decisions, image conditions and control error.

- **[2026-05] [A Kriging-Markov hybrid method for real-time spatiotemporal indoor daylight prediction under data-sparse and sensor-limited conditions toward adaptive daylight control applications](https://doi.org/10.1016/j.buildenv.2026.114465)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114465)

  Kriging spatial interpolation and Markov state transitions predict unmeasured positions and short-term illuminance with limited sensors and historical data.

  Unmeasured spatial locations and near-future times form two prediction targets. Explicit sensor counts/layouts, history and horizons support separate Kriging, Markov and combined-model tests, followed by evaluation with a fixed controller.

- **[2026-04-15] [Enabling scalable, human-centric daylight assessment: A validated open-source sensing system for spatial-spectral monitoring in buildings](https://doi.org/10.1016/j.buildenv.2026.114364)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114364) · [Code](https://github.com/NMBU-BuildingPhysics/SpatialSpectralMonitoring)

  A 21-channel spectrometer and HDR fisheye camera synchronize spectral and luminance measurements, with cosine-response, thermal-drift, and camera-response calibration.

- **[2026-04-15] [A spatiotemporal indoor thermal and visual quality prediction framework based on a structured multi-branch CNN–LSTM network](https://doi.org/10.1016/j.buildenv.2026.114378)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114378)

  Spatial clustering defines zones, a multi-branch CNN–LSTM learns spatial and temporal features, and SHAP–NMI combines input contributions with feature associations.

- **[2024-10-04] [Fusing Transformer and diffusion for high-resolution prediction of daylight illuminance and glare based on sparse ceiling-mounted input](https://doi.org/10.1016/j.buildenv.2024.112163)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2024.112163)

  Transformer and diffusion map sparse ceiling measurements to illuminance and DGI fields while varying sensor quantity and position.

### Glare, preferences, and visual experience

- **[2026-12-05] [Performance Assessment of a Bio-inspired Adaptive Shading System for Improved Daylighting and Glare Control: An Office Building Case Study](https://solarlits.com/article/jd-2026-00061)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00061)

  Translate radial chromatophore motion into hexagonal membrane arrays. Panel-wise solar exposure drives parametric apertures; compare vertical eye illuminance and DGP with the original facade.

- **[2026-11-15] [EEG-based investigation of indoor occupant tolerance under “three elements of stimuli”: Taking glare perception as an example](https://doi.org/10.1016/j.enbuild.2026.118222)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118222)

  Annual daylight simulation and K-means define 14 stimuli replayed by a controlled source. Wavelet EEG features and intolerance behavior are jointly analyzed; classifiers identify discomfort-associated windows before behavior.

- **[2026-11-01] [Non-intrusive prediction of daylight glare probability using CNN-based algorithm for indoor daylighting and solar control](https://doi.org/10.1016/j.solener.2026.115035)** · *Solar Energy*

  [Paper](https://doi.org/10.1016/j.solener.2026.115035)

  A CNN combines non-intrusive HDR features with target coordinates to predict window-facing DGP; occupant-view HDR processed with Evalglare supplies location-specific references.

- **[2026-11-01] [Task-dependent effects of dynamic daylight on alertness and cognitive control in a university multimedia classroom](https://doi.org/10.1016/j.buildenv.2026.115154)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115154)

  Repeated measures cross three curtain apertures and three times of day, recording SART, Stroop, ratings, ECG and fNIRS. Mixed models analyze task/time and illuminance-variability associations.

- **[2026-10-08] [Explainable artificial intelligence for multimodal visual comfort prediction: Integrating environmental, physiological, and perceptual data](https://doi.org/10.1177/1420326X261490703)** · *Indoor and Built Environment*

  [Paper](https://doi.org/10.1177/1420326X261490703)

  HDR luminance, heart-rate variability, electrodermal activity and perceptual responses feed six ensemble classifiers; SHAP characterizes feature contributions.

- **[2026-08-13] [When the sun is in occupants' field of view: assessing discomfort glare, thermal comfort, and overall comfort](https://doi.org/10.1016/j.enbuild.2026.118099)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118099) · [PDF](https://www.sciencedirect.com/science/article/pii/S037877882601159X/pdf)

  Radiance supports neutral-filter selection for two glare and two thermal conditions. Environmental, physiological and questionnaire data feed mixed-effects analysis of overall comfort.

- **[2026-07-27] [A human–shading interaction approach for deriving personal vertical illuminance setpoints for shading control in shared offices](https://doi.org/10.1016/j.buildenv.2026.115047)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115047)

  Human-shading interactions and HDR vertical illuminance yield personal thresholds, analyzed by time, workstation, viewing direction, and response delay.

  The 90th percentile defines a context-specific behavioral threshold, with workstation, view and time defining samples. Comparisons can distinguish operators from affected colleagues and record action delay, vertical illuminance and explicit preference feedback.

- **[2026-07-23] [Scene Parameter Saliency via Differentiable Light Transport](https://arxiv.org/abs/2607.21562)** · *BMVC 2026*

  [Paper](https://arxiv.org/abs/2607.21562) · [PDF](https://arxiv.org/pdf/2607.21562)

  One backward pass from a scalar image metric gives signed scene-parameter derivatives, which map to views through material identities. UGR, mean luminance and classification logits yield metric-specific parameter rankings.

- **[2026-07] [Assessing daylight, window view, and visual privacy in high-density urban housing: A study of 10,420 rooms in New York City](https://doi.org/10.1016/j.buildenv.2026.114680)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114680)

  RDS, Viewscore, and PSAR evaluate daylight, views, and visual privacy within the DVP analysis framework.

- **[2026-06-25] [Interpretable predictive model-based architectural design strategies for mitigating reflected daylight glare in urban residential buildings](https://doi.org/10.1016/j.buildenv.2026.114621)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114621)

  Parametric buildings and solar geometry generate glare labels. XGBoost predicts DGP and SHAP attributes geometric features, with reported RMSE 0.0413.

  Reported DGP RMSE is 0.0413; SHAP describes attribution to features such as incidence and solid angles. Simulation-label fitting, occupant glare responses and end-to-end computational cost can be reported separately; 0.87 ms concerns model evaluation.

- **[2026-06-25] [A machine learning approach for predicting thermal and visual comfort in naturally ventilated hospital buildings in rural regions](https://doi.org/10.1016/j.buildenv.2026.114663)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114663)

  Six model families combine grid search, RFECV and SHAP to predict visual and thermal comfort from field environmental and occupant features.

- **[2026-06] [The influence of daytime on discomfort glare: Results of an inter-laboratory comparative study](https://doi.org/10.1016/j.enbuild.2026.117470)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117470)

  Bayesian ordinal analysis compares morning and afternoon judgments under matched stimuli in Argentina, Denmark, and Germany, with location-dependent afternoon-discomfort trends.

- **[2026-05] [Quantifying visual comfort of daylight in offices: An experimental study linking illuminance to visual perception factors](https://doi.org/10.1016/j.jobe.2026.116225)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.116225)

  Adjustable blinds support paper and VDT tasks while illuminance and subjective brightness, glare, and uniformity are measured together.

- **[2026-05] [A virtual reality investigation of dual-aspect classroom daylighting: balancing adolescent satisfaction and daylight provision](https://doi.org/10.1016/j.enbuild.2026.117249)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117249)

  A field classroom informs digital/VR scenes. Validation and main experiments collect satisfaction, cognition and visual behavior, combined with annual climate-based daylight metrics for window orientation, size and views.

- **[2026-04] [User-centered multi-objective optimization of photovoltaic blinds geometric design integrating daylighting, energy, and visual preference via XGBoost, NSGA-II, discrete choice experiments](https://doi.org/10.1016/j.jobe.2026.115883)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115883)

  XGBoost, NSGA-II, and VR discrete-choice experiments add user preferences to selection among geometrically and physically feasible blind designs.

  VR discrete choices interpret and select performance-constrained Pareto designs. Fixed geometry sets, visual presentation and choice budgets support separate daylight, energy, choice-probability and long-term use-feedback metrics.

- **[2026-02-01] [Learning personalized visual comfort: A data-driven adaptive shading control framework using artificial intelligence](https://doi.org/10.1016/j.enbuild.2025.116801)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116801)

  A CNN learns personal illuminance and DGP ranges from blind overrides, training on 4,860 simulated personas before a preliminary one-occupant field test.

  The 4,860 simulated profiles and preliminary one-occupant field test have separate scopes. Approximately 70% mismatch reduction and 68%→83% acceptance mainly concern simulation. Override events, inactive periods and explicit preferences can be reported with cross-person adaptation budgets.

- **[2026-01-01] [Toward AI-assisted, human-centered daylighting operation: Non-invasive daylighting preference evaluation using deep learning](https://doi.org/10.1016/j.buildenv.2025.113761)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113761)

  A CNN learns individual preference from luminance-similarity maps of adjacent visual conditions, including views from less intrusive camera positions.

  Four participants and ten HDR cameras support paired preference learning for adjacent visual conditions. Person, paired-event and workstation splits support separate near-/far-window results, followed by independent-office evaluation.

- **[2025-10-12] [Automatic evaluation and analysis of indoor visual comfort for sustainable building design using interpretable ensemble learning](https://doi.org/10.1016/j.autcon.2025.106582)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2025.106582) · [Code](https://github.com/sggesf/IndoorVisualComfort-Stacking-SHAP) · [Dataset](https://github.com/sggesf/IndoorVisualComfort-Stacking-SHAP)

  Stacked models and SHAP support fast multi-indicator visual-comfort evaluation from simulated labels, accompanied by an author notebook and example tables.

  Ensembles fit simulated daylight/glare labels and SHAP describes attribution. Fixed labels and budgets support IQR retention, high-glare coverage and per-metric errors, with subjective occupant evaluation as an independent external layer.

### Lighting and shading control

- **[2026-11] [Real-time dimming control of integrated daylight and electric lighting systems using a multimodal generative surrogate model](https://doi.org/10.1016/j.buildenv.2026.115203)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115203)

  A multimodal surrogate predicts electric-light contribution fields from field-validated simulations. Heuristic power selection uses current total illuminance as feedback for the next control cycle.

- **[2026-09-22] [Multi-objective intelligent optimization and control of indoor thermal and light environment based on NNMPC](https://link.springer.com/article/10.1007/s44163-026-02299-5)** · *Discover Artificial Intelligence*

  [Paper](https://link.springer.com/article/10.1007/s44163-026-02299-5)

  An improved GA-BP predictor updates through chronological training windows. Hybrid NSGA-II/MOPSO searches multiple objectives and sensor feedback connects zoned dimming with HVAC commands.

- **[2026-09-15] [A calibrated white-box digital twin for predictive blind control: A passive strategy to balance solar-driven thermal loads mitigation and daylight availability](https://doi.org/10.1016/j.enbuild.2026.117799)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117799)

  A calibrated white-box model combines monitoring and weather forecasts. Fourteen implemented periods use hourly enumeration of up to 256 blind configurations per room with an indicative daylight filter.

- **[2026-09-10] [An intelligent model for managing visual comfort and building energy consumption through facade control using reinforcement learning](https://www.nature.com/articles/s41598-026-67633-4)** · *Scientific Reports*

  [Paper](https://www.nature.com/articles/s41598-026-67633-4)

  A DQN selects closed, half-open or open façade states using an energy term and DGP penalty, providing a simplified policy-comparison interface across three cities’ weather conditions.

- **[2026-07-15] [Real-time optimization of a dynamic solar PV integrated shading design with data-driven reactive control and spatial daylighting prediction](https://doi.org/10.1016/j.buildenv.2026.114718)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114718) · [Project](https://researchportal.hkust.edu.hk/en/publications/real-time-optimization-of-a-dynamic-solar-pv-integrated-shading-d/)

  Vertical translation and single-axis rotation create 255 PV-shading configurations. Spatial daylight and glare surrogates support reactive control alongside view and generation objectives.

  The 255 translation/rotation configurations support spatial daylight/glare prediction. Fixed window geometry, PV accounting and baseline control separate surrogate accuracy, view, generation, lighting and annual net energy, followed by field closed-loop evaluation.

- **[2026-06-26] [Intelligent Control Strategies for Kinetic Façades Using Artificial Neural Networks and Multi-Criteria Decision-Making: Achieving Energy Efficiency and Visual Comfort](https://solarlits.com/article/jd-2026-00119)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00119) · [PDF](https://solarlits.com/jd/pdf/13-347.pdf)

  Two ANNs learn from3200 daylight samples and25740 hourly energy simulations. Fuzzy, exhaustive, weighted-score and vertical-illuminance policies share the resulting prediction interface.

- **[2026-06-26] [Adaptive lighting control in intelligent buildings using artificial neural networks: design, implementation, and experimental validation](https://www.nature.com/articles/s41598-026-58858-4)** · *Scientific Reports*

  [Paper](https://www.nature.com/articles/s41598-026-58858-4) · [PDF](https://www.nature.com/articles/s41598-026-58858-4.pdf)

  An offline-trained feedforward ANN is embedded in a Loxone controller and drives grouped DALI-2 dimming. A60-second feedback loop connects daylight and occupancy with a500lx minimum work-plane requirement.

- **[2026-04-27] [Enhancing Building Energy Efficiency with a Modular AI-based Smart Lighting System](https://doi.org/10.1145/3798095)** · *ACM Transactions on Sensor Networks*

  [Paper](https://doi.org/10.1145/3798095)

  A master luminaire uses SVR daylight estimates to dim slave groups. Outdoor sensing, geometry, reflectance and solar position form inputs; workplane measurements support training and evaluation.

- **[2026] [Using computer-vision AI for occupant-centric control of solar shading](https://doi.org/10.1051/e3sconf/202675704003)** · *BuildSim Nordic 2026 · E3S Web of Conferences*

  [Paper](https://doi.org/10.1051/e3sconf/202675704003) · [PDF](https://vbn.aau.dk/ws/portalfiles/portal/868770292/e3sconf_buildsim-nordic2026_04003.pdf)

  Face detection and fine-tuned VGG-16 classify glare discomfort; outdoor illuminance and rule logic set blind actions, and repeated detection closes the feedback loop.

### Design optimization and inverse problems

- **[2026-12-09] [Artisan3D: Reconstructing 3D Indoor Scenes with Agents that Disambiguate Geometry, Materials, and Lighting](https://arxiv.org/abs/2612.14445)** · *arXiv*

  [Paper](https://arxiv.org/abs/2612.14445) · [PDF](https://arxiv.org/pdf/2612.14445) · [Project](https://fyrichie.github.io/Artisan3D/)

  A planner dispatches five stage agents from measurements. Tools/skills handle geometry, materials and lighting; per-view differences, metrics and semantic checks guide subsequent stages.

- **[2026-12-05] [AIR: Agentic Inverse Rendering of Indoor Lighting and Materials](https://arxiv.org/abs/2612.08726)** · *arXiv*

  [Paper](https://arxiv.org/abs/2612.08726) · [PDF](https://arxiv.org/pdf/2612.08726) · [Project](https://ryu0523.github.io/AIR/) · [Code](https://github.com/Ryu0523/AIR)

  A vision-language agent marks uniform regions, glass/metal facts and lights. Physical tools alternate light-strength and material fits, using uniform regions for light evidence and reporting uncertainty before relighting tests.

- **[2026-12-03] [AI-based DSS framework for multi-objective daylighting optimization of a high-performance office in Nizwa, Oman](https://www.frontiersin.org/journals/built-environment/articles/10.3389/fbuil.2026.1991078/full)** · *Frontiers in Built Environment*

  [Paper](https://www.frontiersin.org/journals/built-environment/articles/10.3389/fbuil.2026.1991078/full) · [PDF](https://publikationen.bibliothek.kit.edu/1000200089/197565108)

  Wallacei searches UDI, cDA, DGP and GA jointly; Pareto analysis and a Composite Performance Score select designs. The labelled alternatives support subsequent DSS development.

- **[2026-12] [Multi-objective generative design of floor plans and windows for energy use, thermal comfort, and daylight performance in a Seoul apartment unit](https://doi.org/10.1016/j.buildenv.2026.115357)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115357)

  Floorplan and window variables are jointly optimized with EnergyPlus evaluation of energy, comfort, and daylight objectives.

- **[2026-11-26] [Daylight and Thermal Trade-offs of Glazing–Overhang Retrofits in a Hot-Coastal Educational Drawing Hall](https://solarlits.com/article/jd-2026-00058)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00058)

  Nine cases cross three glazings and three overhang depths under common annual weather/HVAC. Convert ASE passing area to exposed area, score cooling load in the energy domain, and sweep decision weights.

- **[2026-10-25] [A Multilevel Penalty Function-Based NSGA-II Framework for Vertical Shading Devices: Optimizing Daylight Performance](https://solarlits.com/article/jd-2026-00212)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00212)

  Uniform-depth screening sets the fin-count range. Five height-wise control points define curved profiles; graded penalties guide NSGA-II over UDI, sDA and ASE.

- **[2026-10-25] [Deterministic Daylight Optimization of Rectangular Window Geometry: Extended Sky Factor Screening and Honeybee–Radiance Evaluation](https://solarlits.com/article/jd-2026-00213)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00213)

  Enumerate a finite rectangular-window space, screen with extended Sky Factor and four-point TAD, then evaluate the top 10% of compliant designs—295 states—with Honeybee–Radiance.

- **[2026-10-15] [Multi-objective optimization of daylighting performance and thermal comfort in elevated subway stations: Integrating field calibration and data-driven analysis](https://doi.org/10.1016/j.enbuild.2026.117928)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117928)

  Station-type surveys and five-site measurements calibrate SET* comfort. Ten architectural parameters enter NSGA-II and surrogate/SHAP analysis for joint UDI100–2000 and annual thermal comfort.

- **[2026-10-10] [Parametric Optimization of Shading Devices to Improve Classroom Daylighting Performance](https://solarlits.com/article/jd-2026-00192)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00192)

  Iteratively compare four shading families, lengths and angles in Revit/Insight, combining selected configurations and retaining daylight, visual assessment and lighting energy.

- **[2026-10-05] [Optimizing Daylighting and Energy Performance through Lightwell Placement with Façade Modifications in a Tropical Public Library](https://solarlits.com/article/jd-2026-00191)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00191)

  Compare lightwell placement in plan, then add high windows and light shelves. Point-in-time field illuminance checks the model; annual daylight and relative EUI are evaluated separately.

- **[2026-10-01] [Prediction and multi-objective optimization of daylighting and energy performance in the university library atrium using explainable ensemble model and NSGA-II](https://doi.org/10.1016/j.enbuild.2026.117830)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117830)

  Explainable ensembles, NSGA-II, and multi-criteria selection connect atrium and skylight geometry with daylight and cooling performance.

  Skylight, atrium and adjacent-space parameters jointly define design comparisons. Fixed climate and simulation budgets separate surrogate fitting, NSGA-II search, multi-criteria ranking and final re-simulation, with sensitivity reported by latitude and spatial depth.

- **[2026-10-01] [Multi-objective optimisation of building envelopes: A surrogate-assisted three-tier verification framework](https://doi.org/10.1016/j.buildenv.2026.115340)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115340)

  NSGA-III and a Matérn Gaussian process drive fast search; standards-grade calculations and EnergyPlus/Radiance verify all789 Pareto designs. Analytical search efficiency and high-fidelity front quality receive separate evaluation.

- **[2026-09-20] [Integrating obstruction effect into daylighting design for home-offices through an interpretable decision-tree model](https://doi.org/10.1016/j.buildenv.2026.115291)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115291)

  An interpretable decision tree extracts task-oriented design rules from 11,040 parametric daylight scenes with varying external obstruction.

  The 11,040 parametric scenarios define the rule-learning domain. Fixed cities, materials and solvers support obstruction-grouped comparisons of low-obstruction glare, high-obstruction daylight shortage and rule stability in new parameter domains.

- **[2026-09-20] [Integrated Multi-Metric Evaluation of Fixed External Shading Strategies and Window-To-Wall Ratio in a Hot–Dry, Clear-Sky Climate](https://solarlits.com/article/jd-2026-00188)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00188)

  Cross three WWRs with six fixed shading families against unshaded baselines. Evaluate annual daylight, energy and thermal-comfort hours, then refine horizontal-louver geometry.

- **[2026-09-10] [Multi-Criteria Evaluation of South Classroom Windows Forms in BWh Climate: Daylight Performance, View Quality and Energy Efficiency](https://solarlits.com/article/jd-2026-00187)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00187)

  Hold WWR constant across ten aperture shapes/subdivisions. Combine sDA, ASE, UDI, lighting energy and view quality in MCDM/TOPSIS rankings.

- **[2026-09-09] [Machine-learning-based surrogate models for daylight–glare optimisation in adaptive-reuse heritage buildings](https://doi.org/10.1177/17442591261483172)** · *Journal of Building Physics*

  [Paper](https://doi.org/10.1177/17442591261483172)

  Six five-level control points define 15625 reflector shapes. Tree and MLP surrogates learn from 7500 ClimateStudio simulations; Spearman correlation and Recall@TopK evaluate screening before simulation confirms selected and random candidates.

- **[2026-08-01] [Transfer learning-based multi-physics surrogate modeling and low-carbon optimization for complex public buildings](https://doi.org/10.1016/j.energy.2026.141159)** · *Energy*

  [Paper](https://doi.org/10.1016/j.energy.2026.141159)

  A source-building multi-task network transfers to a shopping mall, reducing target-domain label demand and supporting low-carbon design optimization; daylight belongs to the joint performance task.

- **[2026-07-06] [Glare Mitigation using a Differentiable Unified Glare Rating](https://arxiv.org/abs/2607.04796)** · *EGSR 2026 — Symposium Track*

  [Paper](https://arxiv.org/abs/2607.04796) · [PDF](https://arxiv.org/pdf/2607.04796) · [Code](https://github.com/LinasBeres/differentiable-unified-glare-rating)

  An eye-PSF scattering pass stabilizes Monte Carlo luminance maps; sigmoid masks smooth glare-source segmentation. UGR gradients reach roughness, IOR and emitter masks, with background luminance retaining contrast-aware optimization.

- **[2026-06-15] [An integrated framework for optimizing daylighting and thermal performance of subtropical secondary school buildings via measurement, simulation and machine learning](https://doi.org/10.1016/j.enbuild.2026.117501)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117501)

  Field environments and seven-point sensation votes calibrate thermal evaluation. Rule-based form generation and multi-objective search produce designs; GBR and SHAP describe performance contributions from stories, rows and classroom organization.

- **[2026-06-10] [Optimizing Horizontal Shading Devices for Daylight Performance and Energy Efficiency in Kathmandu's Office Buildings: A Multi-Objective Study Under Current and Future Climate Scenarios](https://solarlits.com/article/jd-2026-00117)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00117)

  Enumerate louver count, depth and angle; identify Pareto designs, impose minimum daylight, and cluster strategies. Compare SSP2-4.5 and SSP5-8.5 climate scenarios.

- **[2026-05-01] [Surrogate model-based design optimization of modular façades under multifunctional scenarios](https://doi.org/10.1016/j.buildenv.2026.114475)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114475)

  A 12-by-18 facade-panel aperture image conditions GAN performance fields, which connect to NSGA-II across three spatial layouts.

  A 12×18 panel grid and three spatial layouts define the Singapore teaching-building case. Fixed search and high-fidelity budgets separate per-evaluation runtime, end-to-end time, DA, glare and thermal comfort, including re-simulation of selected designs.

- **[2026-04-16] [Rapid Evaluation of University Classrooms Using an MLP Classification Model Based on Daylight–Thermal Performance](https://www.mdpi.com/2075-5309/16/8/1566)** · *Buildings*

  [Paper](https://www.mdpi.com/2075-5309/16/8/1566) · [PDF](https://www.mdpi.com/2075-5309/16/8/1566/pdf)

  Historical NSGA-II designs supply Pareto-class labels:312 positives and2188 other designs among2500 alternatives. MLP and tree models directly classify designs for early screening.


[![Connect surveyed prototypes, multi-objective design and classification](assets/figures/classroom-pareto-mlp-2026-fig-01.png)](assets/figures/classroom-pareto-mlp-2026-fig-01.png)

**Connect surveyed prototypes, multi-objective design and classification.** The classroom study connects surveyed data, morphology abstraction, multi-objective optimization, classifiers and SHAP. Daylight, glare and thermal objectives enter evaluation separately; optimization samples and class labels retain their construction stages.

Figure 1 · Jin Yan et al. · [Paper](https://www.mdpi.com/2075-5309/16/8/1566) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-04-12] [Optimization -informed design of office buildings in Egypt’s new capital using supervised machine learning regression and genetic algorithms](https://doi.org/10.1016/j.buildenv.2026.114614)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114614) · [Project](https://discovery.ucl.ac.uk/id/eprint/10224241/)

  Parametric form, glazing ratios and shading connect to environmental simulations. Target-specific regressors and genetic search close a design feedback loop: Bayesian Ridge performs best for EUI and gradient boosting for the other objectives.

- **[2026-01] [Daylight-thermal-energy integrated optimisation framework for gymnasium roofs: Generative adversarial network and random forest non-dominated sorting genetic algorithm](https://doi.org/10.1016/j.jobe.2025.114651)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2025.114651)

  Four skylight variables generate simulations; GAN augmentation supplies RF training material, and NSGA-III searches skylight-BIPV tradeoffs.

- **[2025-07] [A simple yet powerful dimensionality reduction method for annual daylighting prediction and its inverse process via pix2pix](https://doi.org/10.1016/j.jobe.2025.112410)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2025.112410) · [Dataset](https://drive.google.com/drive/folders/1yek8wcMIn5UetRKCa71XmJXRkjJ7iHsF?usp=sharing)

  A 2D encoding of room dimensions and windows supports pix2pix annual-field prediction and inversion from performance maps to aperture configurations.

- **[2022-01] [PCA-ANN integrated NSGA-III framework for dormitory building design optimization: Energy efficiency, daylight, and thermal comfort](https://doi.org/10.1016/j.apenergy.2021.117828)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2021.117828)

  PCA-ANN combines building types with NSGA-III and architect-conditioned selection across multiple objectives.

- **[2021-12] [Multi-objective building design optimization considering the effects of long-term climate change](https://doi.org/10.1016/j.jobe.2021.102904)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2021.102904)

  Morphed future TMY weather drives ANN surrogates and joint energy, comfort, and daylight optimization over a building lifetime.

### Geometry, materials, and spectra

- **[2026-12-01] [Geometrical levels of detail for indoor daylight simulation: An aperture-aware definition](https://doi.org/10.1016/j.buildenv.2026.115367)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115367) · [Code](https://doi.org/10.4121/aea693b6-6626-4862-a09c-2d4d0753d6f2) · [Dataset](https://doi.org/10.4121/aea693b6-6626-4862-a09c-2d4d0753d6f2)

  Area-weighted solid angles describe how interior objects obstruct windows and determine aperture-aware geometry detail.

- **[2026-12-01] [HoliLight: Holistic Lighting Understanding, Estimation, and Editing](https://arxiv.org/abs/2612.02776)** · *arXiv*

  [Paper](https://arxiv.org/abs/2612.02776) · [PDF](https://arxiv.org/pdf/2612.02776) · [Project](https://lvsn.github.io/HoliLight/)

  Photos are treated as panorama center crops. Editable ASG source conditions connect light understanding, HDR generation and relighting; a nine-diffuse-sphere rendering loss constrains downstream light.

- **[2026-11-29] [UniHDR: Universal HDR Reconstruction from a Single Image](https://arxiv.org/abs/2611.40149)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.40149) · [PDF](https://arxiv.org/pdf/2611.40149) · [Code](https://github.com/xpchu/UniHDR)

  Unclipped pixels anchor diffusion in linear response space, with noise-adaptive release steps. Two unanchored generator evaluations estimate the inverse camera response.

- **[2026-10-15] [Single-stage joint diffusion of sky images and clear-sky index for ultra-short-term irradiance forecasting: what the frame-to-irradiance stage discards](https://arxiv.org/abs/2610.21795)** · *arXiv*

  [Paper](https://arxiv.org/abs/2610.21795) · [PDF](https://arxiv.org/pdf/2610.21795)

  One diffusion process co-denoises future sky images and clear-sky indices. An irradiance head reads a denoised sky preview; shared visual/scalar learning retains cross-modal information and yields predictive distributions.

- **[2026-10-01] [Spatiotemporal and occupant-centered assessment of circadian-effective daylight exposure in a single-sided window room in Sapporo](https://doi.org/10.1016/j.buildenv.2026.115046)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115046)

  ALFA crosses window/view orientation, depth, season and weather. Regression and probabilistic assessment evaluate eye-level melanopic EDI and threshold coverage.

- **[2026-09-23] [RoomLight: A 2.5D Illumination Prior for Indoor Environments](https://arxiv.org/abs/2609.28300)** · *arXiv*

  [Paper](https://arxiv.org/abs/2609.28300) · [PDF](https://arxiv.org/pdf/2609.28300) · [Project](https://andreead-a.github.io/RoomLight/) · [Code](https://github.com/andreead-a/RoomLight)

  A VAE jointly decodes HDR radiance and depth into a 2.5D area emitter, supporting finite distance, visibility and parallax in differentiable fitting.

- **[2026-07-19] [Assessing the Accuracy of Multispectral Simulation Tools for Predicting Non-Visual Lighting Metrics in Sports Hall Building](https://solarlits.com/article/jd-2026-00181)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00181)

  Measure vertical illuminance and spectral irradiance; calibrate Lark channel boundaries and factors separately, then compare predictions relevant to CS and melanopic EDI.

- **[2026-07-15] [Advancing spectrally selective window design: From energy–centric to energy–daylight–color coupling](https://doi.org/10.1016/j.buildenv.2026.114708)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114708)

  Eight representative window spectra share spectral-average visible transmittance. Year-long measured 360–830 nm Beijing daylight drives comparisons of color, rendering and melanopic/photopic ratio.

- **[2026-06-26] [AEGIR: Modeling Area Emitters for Indoor Inverse Rendering using Gaussian Splatting](https://arxiv.org/abs/2606.28635)** · *arXiv*

  [Paper](https://arxiv.org/abs/2606.28635) · [PDF](https://arxiv.org/pdf/2606.28635) · [Project](https://darkgeekms.github.io/projects/aegir/)

  2D Gaussian surfaces combine with adaptive anisotropic area emitters. Deferred rendering, multiple importance sampling and staged regularization fit geometry, materials and lighting.

- **[2026-05] [Spectral power distributions regulate pupillary adaptive adjustment via Melanopic equivalent daylight illuminance: A basis for optimizing healthy luminous environments](https://doi.org/10.1016/j.buildenv.2026.114469)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114469)

  CCT and SPD vary at matched luminance while pupil tracking, subjective brightness and EEG are recorded. Conditions matching mel-EDI analyze spectral and color-temperature effects.

- **[2026-04] [Cloud-based application for indoor daylight performance analysis through BIM-GIS Integration](https://doi.org/10.1016/j.buildenv.2026.114376)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114376) · [Code](https://github.com/ottertje/compute.rhino3d.appserver)

  BIM, GIS, and Rhino Compute connect room geometry and context for daylight analysis. SBI-AM relates to DA, while Sky Lumen has a weaker association.

- **[2026-03-05] [Full Dynamic Range Sky-Modelling For Image Based Lighting](https://arxiv.org/abs/2603.05758)** · *arXiv*

  [Paper](https://arxiv.org/abs/2603.05758) · [PDF](https://arxiv.org/pdf/2603.05758) · [Project](https://ianmaquignaz.gitlab.io/projects/deep_sky/icarus/)

  HDR skies become synchronized LDR brackets with per-exposure and bracket-level discrimination before FDR fusion. Solar position and cloud semantics condition generation, with image quality and light transport scored together.

- **[2026-03] [Predicting pedestrian-level melanopic illuminance from multi-source urban data with explainable machine learning](https://doi.org/10.1016/j.buildenv.2026.114276)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114276)

  XGBoost combines 652 spectral measurement points with satellite, vegetation, building, and POI variables to map nighttime melanopic EDI.

- **[2026-03] [Clustering-derived prototypical spectral profiles of glazing for energy, daylighting, and circadian performance](https://doi.org/10.1016/j.buildenv.2026.114239)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114239)

  Two-stage clustering reduces 6,269 IGDB spectra to 25 representative profiles for energy, daylight, and the article-defined sCDA metric.

- **[2026-02] [Semi-automated indoor geometry reconstruction for daylight simulation](https://doi.org/10.1016/j.buildenv.2025.114045)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114045) · [Project](https://repository.tudelft.nl/record/uuid%3A2270d2fe-e0f9-4c50-bf58-0f70ee874cc6)

  Point clouds yield permanent surfaces and window boundaries for Radiance, evaluated with geometric distances and daylight metrics.

- **[2024-03] [Influence of geometrical levels of detail and inaccurate material optical properties on daylight simulation](https://doi.org/10.1016/j.enbuild.2024.113924)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2024.113924)

  Monte Carlo perturbations examine geometric detail and material optical uncertainty in daylight simulation.

### Urban solar and shadow interfaces

- **[2026-12-15] [Modeling global vertical solar illuminance on building façades using adaptive neuro-fuzzy inference systems under all-sky conditions](https://doi.org/10.1016/j.enbuild.2026.118361)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118361)

  ANFIS estimates vertical illuminance from DNI, DHI, and the cosine of facade incidence. Training uses 2024, with independent records from 2019-2023 and 2025.

- **[2026-11-18] [ShadowTransfer: A Geographic Transfer Benchmark for Overhead Shadow Detection](https://neurips.cc/virtual/2026/poster/139054)** · *NeurIPS 2026 — Evaluations and Datasets*

  [Paper](https://neurips.cc/virtual/2026/poster/139054) · [Project](https://shagun8.github.io/shadowtransfer/) · [Code](https://github.com/shagun8/shadowtransfer) · [Dataset](https://huggingface.co/datasets/shagunmittal/ShadowTransfer)

  A benchmark with 4,500 human-verified masks and leave-one-city-out evaluation compares adaptation methods and feature-confidence behavior.

- **[2026-10-14] [Optimizing the Tree Allocation Problem for Sustainable Neighborhoods Using Surrogate Models for Daylight, Solar Radiation, Outdoor Comfort, and View Assessment](https://solarlits.com/article/jd-2026-00193)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00193) · [PDF](https://solarlits.com/jd/pdf/13-646.pdf)

  For each allocation type,1000 simulated samples train ANN predictions of UTCI and façade radiation. NSGA-II searches20 parameters with UDI and green-view constraints; K-means groups representative designs into five clusters.

- **[2026-10] [How do urban morphology and façade design parameters synergistically affect building energy use, daylight, and outdoor thermal comfort? Explainable machine learning-based approach](https://doi.org/10.1016/j.buildenv.2026.115010)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115010)

  LHS samples urban-form/facade combinations in Grasshopper. Physical simulations produce EUI, DF and UTCI for interpretable surrogate modeling and SHAP interaction/threshold analysis.

- **[2026-09-10] [Bidirectional Multimodal Fusion of Sky Images and Time-Series for Solar Forecasting with Large Language Models](https://arxiv.org/abs/2609.11135)** · *arXiv*

  [Paper](https://arxiv.org/abs/2609.11135) · [PDF](https://arxiv.org/pdf/2609.11135)

  Aligned sky-image and series patches undergo bidirectional fusion before mapping to LLM embeddings. Evaluation stratifies cloudy/clear and few-shot conditions.

- **[2026-09-01] [Urban daylight model with open-source and GIS-based tools: A case study in Italy](https://doi.org/10.1016/j.buildenv.2026.114971)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114971)

  QGIS, Blender, and VI-Suite connect 100 facade-room prototypes with about 29,000 facade planes, transferring Radiance outputs to urban buildings.

- **[2026-08-06] [FarSky: Task-Aware Latent-Space Coupling for Generative Intra-Hour Solar Forecasting](https://arxiv.org/abs/2608.11254)** · *arXiv*

  [Paper](https://arxiv.org/abs/2608.11254) · [PDF](https://arxiv.org/pdf/2608.11254)

  A multitask autoencoder reconstructs skies and estimates irradiance; diffusion forecasts future latents, directly decoding numerical forecasts and stochastic ensembles.

- **[2026-05-19] [ShadeBench: A Benchmark Dataset for Building Shade Simulation in Sustainable Society](https://doi.org/10.1145/3770855.3819044)** · *KDD 2026 — AI for Sciences*

  [Paper](https://doi.org/10.1145/3770855.3819044) · [Project](https://darl-genai.github.io/shadebench/) · [Code](https://github.com/LongchaoDa/DeepShade_repo) · [Dataset](https://huggingface.co/datasets/DARL-ASU/ShadeBench)

  Aligned satellite images, simulated shadows, text, and 3D building meshes form a multi-task shade benchmark in the KDD AI for Sciences track.

- **[2026-03-16] [Integrating Weather Foundation Model and Satellite to Enable Fine-Grained Solar Irradiance Forecasting](https://doi.org/10.1145/3770855.3818436)** · *KDD 2026 Applied Data Science*

  [Paper](https://doi.org/10.1145/3770855.3818436) · [Code](https://github.com/DAMO-DI-ML/Baguan-solar)

  Baguan-solar combines a weather foundation model with high-resolution satellite data and continuous day-night intermediate states for kilometre-scale, 24-hour forecasts.

- **[2026-02-01] [LightCity: An Urban Dataset for Outdoor Inverse Rendering and Reconstruction under Multi-illumination Conditions](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_LightCity_An_Urban_Dataset_for_Outdoor_Inverse_Rendering_and_Reconstruction_ICCV_2025_paper.html)** · *ICCV 2025*

  [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_LightCity_An_Urban_Dataset_for_Outdoor_Inverse_Rendering_and_Reconstruction_ICCV_2025_paper.html) · [Project](https://23wjj.github.io/LightCity/) · [Dataset](https://huggingface.co/datasets/whalejj/LightCity)

  More than 300 sky maps and 50,000 images support intrinsic decomposition, inverse rendering, and reconstruction under varied lighting.

### Visual lighting and inverse-rendering interfaces

- **[2026-03-02] [Radiometrically Consistent Gaussian Surfels for Inverse Rendering](https://proceedings.iclr.cc/paper_files/paper/2026/hash/58cbe393b4254da8966780a40d023c0b-Abstract-Conference.html)** · *ICLR 2026*

  [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/58cbe393b4254da8966780a40d023c0b-Abstract-Conference.html) · [Project](https://qbhan.github.io/radiogs-page/) · [Code](https://github.com/qbhan/RadioGS-public)

  Gaussian surfels learn radiance residuals against physical rendering, supervising indirect light at unseen views through 2D Gaussian ray tracing.

- **[2026-01-20] [VENI: Variational Encoder for Natural Illumination](https://openaccess.thecvf.com/content/CVPR2026/html/Walker_VENI_Variational_Encoder_for_Natural_Illumination_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Walker_VENI_Variational_Encoder_for_Natural_Illumination_CVPR_2026_paper.html) · [Project](https://paul-pw.github.io/veni/) · [Code](https://github.com/paul-pw/veni) · [Dataset](https://github.com/paul-pw/veni#download-data-and-pretrained-models)

  A VN-ViT encoder and conditional neural field form an SO(2)-equivariant VAE with smooth natural-light latent representations.

- **[2025-12-24] [MVInverse: Feed-forward Multiview Inverse Rendering in Seconds](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_MVInverse_Feed-forward_Multiview_Inverse_Rendering_in_Seconds_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_MVInverse_Feed-forward_Multiview_Inverse_Rendering_in_Seconds_CVPR_2026_paper.html) · [Project](https://maddog241.github.io/mvinverse-page/) · [Code](https://github.com/Maddog241/mvinverse)

  A feed-forward model recovers consistent albedo, roughness, metallicity, normals, and shading, with consistency adaptation on unlabeled real video.

- **[2025-12-15] [Lighting in Motion: Spatiotemporal HDR Lighting Estimation](https://openaccess.thecvf.com/content/CVPR2026/html/Bolduc_Lighting_in_Motion_Spatiotemporal_HDR_Lighting_Estimation_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Bolduc_Lighting_in_Motion_Spatiotemporal_HDR_Lighting_Estimation_CVPR_2026_paper.html) · [Code](https://github.com/Eyeline-Labs/LiMo)

  Diffusion predicts mirror and diffuse spheres at several exposures; relative 3D positions condition probes and differentiable rendering combines them into HDR environment maps.

- **[2025-11-28] [GLOW: Global Illumination-Aware Inverse Rendering of Indoor Scenes Captured with Dynamic Co-Located Light & Camera](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_GLOW_Global_Illumination-Aware_Inverse_Rendering_of_Indoor_Scenes_Captured_with_CVPRF_2026_paper.html)** · *CVPR 2026 Findings*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_GLOW_Global_Illumination-Aware_Inverse_Rendering_of_Indoor_Scenes_Captured_with_CVPRF_2026_paper.html) · [Project](https://glow-inverse-rendering.github.io/) · [Code](https://github.com/GLOW-Inverse-Rendering/glow-release)

  Implicit surfaces and a dynamic radiance cache jointly recover geometry and reflectance while modeling near-field light, highlights, and interreflection.

### Physical references and standards

- **[2026-11-13] [Diffuse Horizontal Illuminance Estimation and Predictive Uncertainty Quantification for Daylighting Applications](https://solarlits.com/article/jd-2026-00016)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00016)

  Type-1 Sugeno ANFIS estimates diffuse illuminance and an Interval Type-2 extension supplies per-sample intervals. Inputs combine DHI, solar altitude and zenith luminance, with reduced-sensor alternatives.

- **[2023] [ANSI/IES LM-83-23: Approved Method: IES Spatial Daylight Autonomy (sDA) and Annual Sunlight Exposure (ASE)](https://ies.org/products/approved-method-ies-spatial-daylight-autonomy-sda-and-annual-sunlight-exposure-ase/)** · *ANSI/IES LM-83-23*

  [Paper](https://ies.org/products/approved-method-ies-spatial-daylight-autonomy-sda-and-annual-sunlight-exposure-ase/)

  ANSI/IES LM-83-23 updates annual spatial-daylight evaluation, providing versioned definitions for surrogate outputs.

- **[2018] [CIE S 026/E:2018 CIE System for Metrology of Optical Radiation for ipRGC-Influenced Responses to Light](https://doi.org/10.25039/s026.2018)** · *CIE S 026/E:2018*

  [Paper](https://doi.org/10.25039/s026.2018)

  CIE S 026/E:2018 defines spectral sensitivities and quantities for five photoreceptor classes over 380-780 nm.

- **[2013-09] [The Five-Phase Method for Simulating Complex Fenestration with Radiance](https://bies.lbl.gov/publications/five-phase-method-simulating-complex)** · *LBNL Technical Report*

  [Paper](https://bies.lbl.gov/publications/five-phase-method-simulating-complex)

  The five-phase method separates direct solar contributions from sky and interreflection components of the three-phase framework.

- **[2013-01] [A validation of the Radiance three-phase simulation method for modelling annual daylight performance of optically complex fenestration systems](https://doi.org/10.1080/19401493.2012.671852)** · *Journal of Building Performance Simulation*

  [Paper](https://doi.org/10.1080/19401493.2012.671852)

  Radiance three-phase simulations are validated for annual daylight, supplying a measured reference for rapid matrix calculations.

- **[2012] [LM-83-12: Approved Method: IES Spatial Daylight Autonomy (sDA) and Annual Sunlight Exposure (ASE)](https://webstore.ansi.org/preview-pages/IESNA/preview_IES%2BLM-83-12.pdf)** · *LM-83-12*

  [Paper](https://webstore.ansi.org/preview-pages/IESNA/preview_IES%2BLM-83-12.pdf)

  LM-83-12 establishes the annual spatial metrics used by many later surrogate studies.

- **[2001-09] [Validation of dynamic RADIANCE-based daylight simulations for a test office with external blinds](https://doi.org/10.1016/s0378-7788(01)00058-5)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/s0378-7788(01)00058-5)

  DAYSIM combines daylight coefficients and the Perez sky model and compares predictions with measurements under 10,097 sky conditions.

### Selected classics

- **[2006-07] [Evaluation methods and development of a new glare prediction model for daylight environments with the use of CCD cameras](https://doi.org/10.1016/j.enbuild.2006.03.017)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2006.03.017)

  CCD luminance measurements and subjective responses support the development of DGP for view-dependent glare evaluation.

- **[2005-03] [Useful daylight illuminance: a new paradigm for assessing daylight in buildings](https://doi.org/10.1191/1365782805li128oa)** · *Lighting Research & Technology*

  [Paper](https://doi.org/10.1191/1365782805li128oa)

  UDI uses weather-driven annual absolute-illuminance sequences to describe insufficient, useful, and excessive daylight beyond a static-factor view.

- **[1994-07-24] [The RADIANCE lighting simulation and rendering system](https://doi.org/10.1145/192161.192286)** · *SIGGRAPH 1994*

  [Paper](https://doi.org/10.1145/192161.192286) · [Code](https://github.com/LBNL-ETA/Radiance) · [Dataset](https://www.radiance-online.org/download-install/radiance-source-code)

  Backward ray tracing combines deterministic and stochastic treatments of reflection, transmission, and complex geometry, underpinning many surrogate labels.

- **[1993-03] [All-weather model for sky luminance distribution—Preliminary configuration and validation](https://doi.org/10.1016/0038-092x(93)90017-i)** · *Solar Energy*

  [Paper](https://doi.org/10.1016/0038-092x(93)90017-i)

  Routine irradiance measurements parameterize sky luminance from overcast to clear conditions for climate-based simulation.

- **[1983-06-01] [Daylight coefficients](https://doi.org/10.1177/096032718301500201)** · *Lighting Research & Technology*

  [Paper](https://doi.org/10.1177/096032718301500201)

  Daylight coefficients map sky luminance to indoor point illuminance in a matrix representation for efficient sky sequences.
