# Research Insights

## 1. Geometry and space: make representations respond to explicit design changes

- **Geometry representations and window contributions.** Floorplan CNNs and GANs map layouts to daylight outputs. [MHF](https://doi.org/10.1016/j.enbuild.2026.117541) additionally encodes partition fields, while multi-window DA studies connect annual aggregation with window combinations. Geometry encoding and temporal aggregation determine different parts of the available information.

  Test new partitions, concave spaces, exterior obstructions, and window combinations separately. Then keep the hourly physical sequence fixed when studying annual compression. Organizing tests by edit type can locate generalization errors and guide input representations for design changes.

  [The SegFormer DF study](https://arxiv.org/abs/2610.33737) predicts each window's DF contribution and combines them before evaluating continuous DF, threshold area, and low-DF regions. Together with annual multi-window research, it motivates retaining a composable transport quantity before applying the task's indicator definition.

  Hold out source buildings and vary window combinations, balcony obstruction, and material inputs separately. Tracking how local errors enter area and room means can locate decision-sensitive regions. Threshold-focused sampling can then be compared with uniform sampling, retaining each region's room count and evaluation mask.

- **Graph structures, operators and source distances.** [CUGERLight](https://doi.org/10.1016/j.buildenv.2025.114141) encodes spaces, surfaces, glazing, and dihedral angles in a graph. MHF represents interior organization through partition fields. The representations provide different interfaces for geometric and optical information.

  Fix geometry, weather, and training budgets; ablate topology, angles, and materials separately, using whole-room holdouts. This can locate the benefit of each feature group. Evaluate equation residuals alongside illuminance to examine how representation priors interact with physical constraints.

  The [eCAADe surrogate](https://doi.org/10.52842/conf.ecaade.2026.1.381) compares homogeneous sensor grids and heterogeneous window/sensor graphs, independently tuning five operators. The [physical-embedding model](https://doi.org/10.1016/j.buildenv.2025.114141) incorporates surface relations. Fix rooms, DF labels and total tuning trials while crossing node semantics, relational features and operators; hold out rooms, rotations, scales and grid densities separately. Error and run variance reveal the test transformations under which geometric relations provide stable value.

  [RoomLight](https://arxiv.org/abs/2609.28300) represents HDR radiance with depth; [AEGIR](https://arxiv.org/abs/2606.28635) fits emitter extent and angular profiles. Both place sources in space, supporting comparisons near windows, below fixtures and deep inside rooms.

  Fix room geometry, materials and total emission while varying distance and area. Compare far-field maps, depth panoramas and area emitters through spatial illuminance, soft shadows, view luminance and parameter error. Representation choices then correspond to explicit design scales.

- **Openings, occlusion and parameter sensitivity.** [Aperture-aware GLoD](https://doi.org/10.1016/j.buildenv.2026.115367) and geometry–material perturbation studies show how simulation labels respond to input details. Point-cloud-to-daylight workflows exhibit different error distributions for sDA, ASE, and local UDIa.

  Allocate modeling effort according to the contribution of windows, obstructions, and materials to the target output. Check both workplanes and viewing directions to align labels with deployment geometry. Recording reconstruction and surrogate errors separately can guide the next investment in geometry or modeling.

  The [ten-window comparison](https://doi.org/10.15627/jd.2026.29) fixes WWR while evaluating daylight, lighting energy and views. The [library study](https://doi.org/10.15627/jd.2026.33) connects lightwell placement with high windows and shelves. Hold glazing area, transmittance and weather constant while crossing aperture height, subdivision and depth. Evaluate deep zones, window zones and viewpoints separately, then test whether geometric surrogates capture distribution changes at equal area.

  [Metric Saliency](https://arxiv.org/abs/2607.21562) computes UGR and mean-luminance derivatives through one transport pipeline. Reflective hotspots and broad surfaces receive metric-specific rankings. Define perturbations through feasible material ranges, tolerances and units, then compare normalized derivatives, finite differences and Morris screening. Apply independent small changes to top-k parameters and score realized effects. Repeating across views/skies produces a metric–parameter–view table for allocating simulation and sensing effort.

## 2. Photometric interfaces: connect intermediate representations to building metrics

- **Radiance and chained information flows.** [RadioGS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/58cbe393b4254da8966780a40d023c0b-Abstract-Conference.html) constrains radiance and physical-rendering residuals; GLOW addresses moving near-field interreflection; LiMo recovers spatially and temporally varying HDR probes. These provide different paths from visual representations to environmental light fields.

  Fix geometry and materials, convert recovered fields into workplane lux and view-dependent DGP, and report image quality and photometric error separately. Perturb exposure, light-source motion, and bright tails to characterize their value for building tasks and locate calibration needs.

  [MTL-Light](https://doi.org/10.3390/buildings16102025) connects Mean, Min, Max, and DFdepth from the same field. Out-of-fold predictions form upstream training features, while trained-model outputs pass forward at test time. This interface exposes how global statistics help extreme and threshold-related targets and how upstream error propagates.

  With splits, inputs, and tuning fixed, compare independent targets, parallel outputs, and alternative chain orders, then perturb upstream predictions. Jointly tracking minima, continuous compliant depth, and design ranking could locate the value of shared information for a design decision.

- **Controlled editing and semantic light sources.** [Artisan 3D](https://arxiv.org/abs/2612.14445) organizes patches, edges, bright spots and materials into four ambiguity groups. Tools, skills and per-view checks guide subsequent stages. A bright architectural surface can involve reflectance, direct light and reflections, each producing a testable editing response.

  Change lights, materials and occlusion separately at one location, retaining difference images and illuminance responses. Match tool/render budgets across planning, skills and fitting to connect semantic decisions to measurable lighting changes.

  [HoliLight](https://arxiv.org/abs/2612.02776) connects understanding, panorama generation and relighting through ASG parameters, with a nine-sphere rendering loss. A light can retain its identity across photos, panoramas and edited outputs.

  Change direction, intensity and activation in sequence at fixed materials/cameras. Track ASG parameters, integrated maps and work-plane illuminance. Split original panoramas before extracting crops, bringing edit consistency and data grouping into one protocol.

## 3. Observation and prediction: specify spectral, sky and temporal information together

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

- **High-risk events and HDR calibration.** The [XGBoost reflected-glare surrogate](https://doi.org/10.1016/j.buildenv.2026.114621) estimates DGP rapidly. Related review work organizes validation questions around geometry, reflection, and human perception. Low solar elevations and large reflection solid angles define concrete stress scenarios.

  Within these scenarios, record missed threshold events, false alarms, and independent perceptual outcomes. Use SHAP to propose candidate façade changes, then simulate the modified geometry. This tests how feature contributions relate to actual improvements.

  [Sports-hall calibration](https://doi.org/10.15627/jd.2026.23) adjusts channel boundaries and factors, achieving vertical-illuminance errors from −0.4% to +1.5%. Connect this interface to glazing spectra and eye-level exposure. Hold out luminaires and points under electric lighting, then add daylight mixtures, transmission spectra and gaze. Retain separate illuminance, spectral, CS and m-EDI errors at each stage to define calibration scope and surrogate targets.

  [UniHDR](https://arxiv.org/abs/2611.40149) anchors linear measurements in unclipped pixels and separately scores highlight energy, quantiles and spatial placement. Rendered spheres connect reconstructed radiance with its lighting effect.

  Fix response curves, exposure and noise while crossing anchoring and highlight generation; add absolute photometric references inside a room. Report measured-region drift, highlight energy, sun direction and illuminance error to trace HDR reconstruction into glare/daylight calculations.

- **Multimodal labels and sky boundaries.** The [rural-hospital study](https://doi.org/10.1016/j.buildenv.2026.114663) compares six model families on 529 responses: visual LightGBM accuracy is 81% and thermal RF accuracy 62%. This supplies a concrete starting point for multi-task comparisons under one sensor configuration. Fix people, periods, spaces and tuning trials while adding illuminance, geometry and multi-domain information. Evaluate task-specific Macro-F1, calibration and coverage. Fold-contained feature selection and retained question identities connect acquisition cost with each subjective target.

  [Icarus](https://arxiv.org/abs/2603.05758) jointly generates exposure brackets before fusion;512² maps give an approximately 0.5°solar disk explicit spatial support. Match sun position, cloud conditions and exposure calibration across single-map models, bracket models and measured HDR skies in one room. Score solar-disk energy, integrated light, direction and indoor illuminance/glare while sweeping resolution, fusion and samples. Hold out clear, occluded-sun and overcast conditions to test how generated boundaries affect building-performance rankings.

  [FarSky](https://arxiv.org/abs/2608.11254) supplies future sky/irradiance samples; [RoomLight](https://arxiv.org/abs/2609.28300) and [HoliLight](https://arxiv.org/abs/2612.02776) supply spatial or semantic light interfaces. Combine weather, window transport, indoor distribution and shading actions for one room.

  Match horizon, path budgets and actuation delay, then score illuminance compliance, glare violations, action frequency and distribution uncertainty by complete weather event. Forecast errors and realized actions jointly reveal the value of observations, representations and control policies.

## 4. Evaluation and physical checks: retain metrics, people and actual outcomes

- **Operation order and staged verification.** [Daylight coefficients](https://doi.org/10.1177/096032718301500201) map sky luminance to illuminance. All-sky models define weather boundaries, while DAYSIM and the five-phase method address temporal behavior and direct sunlight. Multi-window DA additionally involves thresholding and annual aggregation.

  Use the same hourly physical sequence to compare combining windows before aggregation with combining already aggregated single-window results. This quantifies information retained by compression. Stratifying combination errors by orientation and weather can guide annual surrogate targets.

  [MOBO-Envelope](https://doi.org/10.1016/j.buildenv.2026.115340) links analytical search, standards-grade calculation and external simulators, checking all789 Pareto designs. Separate correlations with ASE and saturated sDA support separate calibration of overexposure and daylight sufficiency. A budget sweep could track hypervolume, feasibility and ranking changes before and after physics verification, with additional checks near sDA and ASE thresholds. The resulting curves connect computational savings with retained selection gains.

- **Glare, virtual experience and mitigation.** The [coordinate-conditioned HDR model](https://doi.org/10.1016/j.solener.2026.115035) derives location-specific DGP from eye-level HDR and Evalglare. The [facial-feedback controller](https://doi.org/10.1051/e3sconf/202675704003) links perceived discomfort to blind actions and checks the final state through human judgment. One supplies a physical reference quantity, the other observes people and actions during control.

  Save HDR, view direction, feedback, blind state and timestamps in each scene. Measure DGP event detection, discomfort classification and glare-removal success separately. Hold out entire scenes and match waiting/action budgets to compare location encoding, perceptual information and feedback rounds through final user outcomes.

  [Dual-aspect classroom VR](https://doi.org/10.1016/j.enbuild.2026.117249) controls window/view combinations. The [sun-in-view experiment](https://doi.org/10.1016/j.enbuild.2026.118099) crosses two light and two thermal conditions with concurrent questionnaires and physiology. Screen window arrangements in VR, then compare full-scale exposures at matched views/tasks. Retain display calibration, eye-level spectra, solar angle and thermal state. Score satisfaction, glare and annual daylight separately to trace geometry through exposure to experience.

  [Differentiable UGR](https://arxiv.org/abs/2607.04796) smooths glare-source boundaries and retains background luminance in the gradient; neutral emitter masks supply a color-preserving control interface. Match observer positions and total light output while sweeping roughness, glass boundaries and mask freedom. Plot UGR, task-plane illuminance, background luminance and color jointly. Re-evaluate under new skies and observer positions through feasible fractions and worst-view outcomes to connect optimization with usable lighting.

- **Aggregate rankings and factual revision.** The [drawing-hall retrofit](https://doi.org/10.15627/jd.2026.43) ranks C9 first across 45 weight settings, with ASE exposure above 10% in all nine alternatives. The [fixed-shading study](https://doi.org/10.15627/jd.2026.30) exposes joint glazing/geometry feasibility. Report raw physical metrics, a threshold-feasible set and rankings within that set. Resample weather, occupancy and weights to expose improvement magnitude, compliance conditions and selection stability together.

  [AIR](https://arxiv.org/abs/2612.08726) uses agent-supplied material facts/light positions and physical parameter fits with uncertainty. Four rooms,132 training images per room and 18 held-out views define explicit comparison units. Match geometry, exposure and agent budgets; add uniform regions, material facts and review progressively. Retain fact revisions and fitted intervals. Three new lighting setups can jointly test brightness scale, materials and shadows before expanding to repeated runs and measured rooms.

## 5. Design and optimization: compare choices under a common high-fidelity budget

- **Candidate ranking and design benefits.** [DPPT](https://doi.org/10.1016/j.jobe.2025.113496), daylight PINNs, and inverse window-design models connect fast prediction with design search. The selected design and its threshold compliance are the operational outputs, making errors near thresholds consequential for filtering and ranking.

  Independently simulate surrogate-selected candidates and record compliance, ranking stability, and threshold reversals. Compare these with mean illuminance error and SSIM to identify improvements that matter for design. Allocating additional simulation to borderline candidates provides a concrete search strategy to test.

  The [heritage-reflector study](https://doi.org/10.1177/17442591261483172) evaluates Spearman correlation and Recall@TopK and confirms both top-ranked and random candidates with simulations. The [classroom MLP](https://doi.org/10.3390/buildings16081566) converts the design pool into Pareto classes. Both make the next simulation batch a learning target. A useful experiment would compare regression ranking, Pareto classification and active sampling under equal label budgets, measuring positive recall, verified selection gain and simulator calls per feasible improvement.

- **Prototype coverage and geometric transfer.** The [urban façade–room study](https://doi.org/10.1016/j.buildenv.2026.114971) maps 100 Catania archetypes to approximately 29,000 façades; the BIM–GIS SBI-AM approach supplies an early-design daylight surrogate. Archetypes, mapped assets, and actual rooms form distinct statistical levels.

  Sample real rooms in held-out neighborhoods and stratify checks by orientation, obstruction, and window configuration. This can measure expansion into new environments. Assigning validation effort to rare forms and heavily obstructed settings can improve the representativeness of the archetype library.

  [Greenhouse-to-mall transfer](https://doi.org/10.1016/j.energy.2026.141159) reports changes in target sample requirements and scratch-training error; the [Egyptian office study](https://doi.org/10.1016/j.buildenv.2026.114614) chooses regressors by performance target. A combined protocol would allocate equal target labels to shared networks, task-specific models, output-layer tuning and full fine-tuning, holding out atrium layouts, glazing ratios and climates. Per-task error and verified design gains would identify the scale at which shared information helps.

- **Constraints, feasible regions and penalties.** In the [tree-allocation study](https://doi.org/10.15627/jd.2026.35), ANN targets are UTCI and radiation, while UDI and green view enter as constraints; thermal and radiation cases use a summer period. Three columns for predicted quantities, checked constraints and final verified outcomes can connect outdoor shade, annual indoor daylight and view requirements. Independent groups for species, leaf seasons and skies could measure feasibility and seasonal gains, clarifying how tree counts, locations and building forms jointly affect design choices.

  [Curved-fin optimization](https://doi.org/10.15627/jd.2026.36) couples five control points with graded NSGA-II penalties. [Kathmandu enumeration](https://doi.org/10.15627/jd.2026.18) retains sixteen of 33 nondominated designs after a daylight constraint. Fix geometry and physical-evaluation budgets across uniform penalties, graded penalties, feasibility-first selection and constraint surrogates. Report first-feasible cost, feasible fraction, front coverage and cross-weather retention to connect search efficiency with engineering utility.

- **Coupled parameters and analytic screening.** The [station study](https://doi.org/10.1016/j.enbuild.2026.117928) separates 551 surveyed buildings, five calibration sites and ten optimization parameters. [School-form modeling](https://doi.org/10.1016/j.enbuild.2026.117501) links rows, stories and classrooms to multiple objectives, while the [urban/facade model](https://doi.org/10.1016/j.buildenv.2026.115010) exposes obstruction context. Compare independent and coupled sampling at equal budgets, hold out complete spaces, and resimulate selected designs for UDI, thermal comfort and energy. Include field-calibration effort to quantify transfer cost.

  The [rectangular-window study](https://doi.org/10.15627/jd.2026.37) enumerates 48905 states and sends 295 candidates to Radiance, separating coverage from detailed evaluation. Give analytical screening, learned ranking and their cascade identical aperture parameters, materials, skies and simulator-call budgets. Optimum recall, calls to the first compliant design and resimulated quality reveal how a surrogate contributes to design search.

## 6. Preferences and control: define benefits by people, actions and time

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

