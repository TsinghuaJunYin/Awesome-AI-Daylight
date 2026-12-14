# Learning daylight fields, annual performance, and useful decisions

Daylight prediction connects a changing sky to geometry, optical materials, a measurement plane, and a use schedule. Machine-learning studies compress different parts of that chain. Some predict lux at a point, some predict annual fields, and others select windows, shading, or lighting actions. The most useful comparison keeps the output definition and the information available at deployment visible throughout the workflow.

## From transport calculations to annual learning targets

[Daylight coefficients](https://doi.org/10.1177/096032718301500201) express sky-to-point transport through a reusable matrix. The [Perez sky model](https://doi.org/10.1016/0038-092x(93)90017-i), read with its [corrigendum](https://doi.org/10.1016/0038-092X(93)90157-J), supplies a weather-dependent sky distribution. [DAYSIM validation](https://doi.org/10.1016/s0378-7788(01)00058-5) compares time-resolved predictions with 10,097 sky conditions in an office with external blinds. [Three-phase validation](https://doi.org/10.1080/19401493.2012.671852) and the [five-phase method](https://bies.lbl.gov/publications/five-phase-method-simulating-complex) develop matrix-based treatment of complex windows and direct sun.

These methods give learning systems a sequence of observable intermediate quantities. Under fixed transport conditions, window contributions can be combined before applying thresholds and occupied-hour aggregation. Keeping a time-resolved or composable representation therefore makes it possible to recompute DA, sDA, UDI, or ASE under explicitly stated postprocessing rules.

[UDI](https://doi.org/10.1191/1365782805li128oa) originally uses 100-2000 lux, while [DayANN](https://doi.org/10.3390/app16062757) uses 300-3000 lux. The [2012 LM-83 method](https://webstore.ansi.org/preview-pages/IESNA/preview_IES%2BLM-83-12.pdf) and [2023 edition](https://ies.org/products/approved-method-ies-spatial-daylight-autonomy-sda-and-annual-sunlight-exposure-ase/) also carry versioned evaluation settings. Thresholds, occupancy, shading, spatial weighting, and whether the output is a fraction or percentage define the target that a surrogate learns.

## Representations make geometry and boundary conditions available to the model

The [2021 general-floorplan study](https://doi.org/10.1016/j.buildenv.2021.108346) uses ResNet for indicators and pix2pix for illuminance maps. A [multimodal GAN](https://doi.org/10.1016/j.enbuild.2023.113876) adds plan and elevation images to material, sun, and sky vectors. A shared-data comparison could separate the value of additional information from the value of fusion by testing image-only, simple concatenation, and the full architecture with identical inputs and tuning budgets.

[MHF](https://doi.org/10.1016/j.enbuild.2026.117541) makes partitions explicit through three geometry-aligned physical-field channels and three semantic channels. Its Guangzhou single-room setting provides a defined test of partition-related obstruction and reflection. Whole-layout, exterior-obstruction, climate, and shading holdouts could identify which changes the six-channel representation preserves. Dark partitioned zones and bright window zones are useful evaluation regions alongside whole-image error.

[CUGERLight](https://doi.org/10.1016/j.buildenv.2025.114141) organizes spaces, surfaces, and glazing as a hierarchy with dihedral-angle features for light propagation, using 1,764 Honeybee-Radiance office models. A matched-input experiment can vary graph structure and edge features separately. [The morphable ANN](https://doi.org/10.1016/j.buildenv.2021.107932) and [AE-ANN for teaching-building clusters](https://doi.org/10.1016/j.scs.2024.105821) offer parametric and compressed-plan comparisons, with layout-family and building-count holdouts connecting representation to transfer.

## Geometry preparation and optical inputs become measurable parts of the workflow

[Geometry-detail and material uncertainty](https://doi.org/10.1016/j.enbuild.2024.113924) examines six spaces through input perturbations. [Aperture-aware GLoD](https://doi.org/10.1016/j.buildenv.2026.115367) instead selects details by their obstruction of windows. In its two-room cases, simplified models overestimate annual illumination by up to 41% at the workplane and 77% across head directions under the stated TAI protocol. The receiving plane therefore changes which geometry details matter.

[Scan-to-daylight reconstruction](https://doi.org/10.1016/j.buildenv.2025.114045) evaluates four reconstructed rooms using both geometric distances and Radiance metrics. Small sDA/ASE differences can coexist with local UDIa differences near 40%. Comparing size-based removal, aperture-aware removal, and a fixed-cost geometry reconstruction could relate preparation time to local and directional light errors.

[Spatial-spectral monitoring](https://doi.org/10.1016/j.buildenv.2026.114364) connects a 21-channel spectral sensor with HDR imaging and calibration. Spectral MAPE of 9.3% and camera-luminance MAPE of 4.1% refer to different channels of measurement. A fixed calibration and physical-unit reference would allow input drift, sky changes, and learned-predictor errors to be evaluated separately.

## Annual aggregation retains a question about timing

[Multi-window DA combination](https://doi.org/10.1016/j.enbuild.2026.117687) predicts single-window DA and learns a morning/afternoon combination. Its reported R² near 0.90 for simple symmetric space and 0.57 for L-shaped space motivates a comparison of geometric and temporal information. Identical single-window annual percentages can arise from coincident or alternating bright periods, producing different combined DA.

A useful experiment would combine hourly illuminance before calculating DA, then compare direct annual-field combination, morning/afternoon learning, and finer temporal bases. Keeping the year, sky, and materials fixed while varying window orientation, obstruction, and partitions could expose the source of combination error. The two-step illustration and proposed evaluation matrix are given in [study comparisons](evidence.md).

## Sensor budgets connect spatial completion with forecasting

[Kriging-Markov](https://doi.org/10.1016/j.buildenv.2026.114465) combines spatial interpolation and temporal state transitions. A crossed test of unmeasured location and future horizon can distinguish current-field completion, future values at observed sensors, and future values at unobserved points. Persistence, Kriging-plus-persistence, pointwise Markov, and the full hybrid form useful budget-matched comparisons.

[Sparse ceiling sensing](https://doi.org/10.1016/j.buildenv.2024.112163) uses Transformer and diffusion to estimate workplane lux and eye-level DGI. The institutional abstract reports DGI>22 event error of 5.55% without blinds and 23.13% with dynamic blinds. Retaining the event confusion matrix, blind-change conditions, and the stated illuminance range below 3,000 lux connects average reconstruction to the decisions that use it.

[Window-image sensing](https://doi.org/10.1016/j.jobe.2026.116166) has 17,344 samples from eleven field days. Cloudy-day holdout produces negative R² for five models despite stronger performance on a separate new day. Whole-day, weather-event, and seasonal evaluation therefore provide distinct independence levels. Camera exposure, glass reflection, time features, and blind state can be varied under a shared event split.

[Multi-point LSTM-XGBoost](https://doi.org/10.1016/j.enbuild.2026.117579) adds three years and 340,312 observations, with different model rankings near windows and corridors. Recording position-specific errors alongside chronological and new-building tests can connect a larger time-series dataset with the intended deployment location.

## Model selection can follow a control threshold

[SolarLab](https://doi.org/10.1016/j.energy.2026.141903) compares seven models and two ceiling-sensor positions using eight months of five-minute observations. XGBoost leads full-range regression, while KNN performs better around the 500-lux dimming threshold. Scores across the full range, the 300-1000-lux control region, and action errors therefore describe complementary aspects of the same predictor.

[ML-RDC](https://doi.org/10.1016/j.buildenv.2026.115203) predicts electric-light contributions and combines a surrogate with heuristic power selection and current-total-illuminance feedback. Its 24 annual numerical cases report 33.8% lighting savings against a half-power reference; 86.89% is an illuminance-compliance proportion under shading. A fixed-controller comparison of physical evaluation, an additive electric-light model, and the multimodal surrogate could localize prediction effects. A second fixed-predictor comparison could vary feedforward and feedback, including sensing, communication, optimization, and actuation time.

[Shadow-corrected stacking](https://doi.org/10.1016/j.enbuild.2026.117116) uses a different information budget: a base predictor plus a BIC-guided correction module under the stated sensor-free testing setup. Comparing shared correction, target-calibrated correction, and retraining would locate transferable structure alongside the cost of geometry and calibration information.

## Preferences, measured planes, and behavior define distinct labels

[DGP](https://doi.org/10.1016/j.enbuild.2006.03.017) connects luminance and subjective glare, while [office perception experiments](https://doi.org/10.1016/j.jobe.2026.116225) connect tasks with horizontal and vertical illuminance. Eighteen young participants provide paper-task preferences of 750-1500 lux on a horizontal plane and VDT-task preferences of 500-2000 lux on a vertical plane. These planes and tasks travel with the ranges.

[Inter-laboratory daytime experiments](https://doi.org/10.1016/j.enbuild.2026.117470) use Bayesian ordinal analysis across three countries and 2,000 resampled datasets per site. The afternoon-discomfort trend differs by location. Participant, session, site, and resampling units are all relevant to a shared comparison.

[HDR preference learning](https://doi.org/10.1016/j.buildenv.2025.113761) uses paired adjacent visual conditions for four occupants, and [personalized shading](https://doi.org/10.1016/j.enbuild.2025.116801) trains on 4,860 simulated personas before a one-person field pilot. [Personal vertical setpoints](https://doi.org/10.1016/j.buildenv.2026.115047) add workstation, view direction, and response delay. Participant-held-out and complete-date tests can connect these labels with independently asked satisfaction and actual overrides, while retaining the operator and affected neighbors separately.

[VR choice and PV-blind design](https://doi.org/10.1016/j.jobe.2026.115883) makes user selection another stage after performance feasibility. Comparing preference selection with a performance-only ranking over the same feasible designs would connect the choice experiment with later satisfaction and control behavior. The [user-oriented control review](https://doi.org/10.1016/j.jobe.2022.105704) provides a taxonomy of spatial, sensing, behavioral, and interaction conditions for organizing that experiment.

## Surrogate optimization adds selection pressure

[Inverse-window pix2pix](https://doi.org/10.1016/j.jobe.2025.112410) connects performance maps to aperture design. Multiple window configurations can satisfy a target, so physical feasibility, re-simulated DA/cDA/UDI, and diversity among valid designs are useful outputs. Background masking and physical-area weighting can make map scores comparable across room sizes.

[Modular-facade GAN](https://doi.org/10.1016/j.buildenv.2026.114475), [gymnasium-roof optimization](https://doi.org/10.1016/j.jobe.2025.114651), [atrium ensembles](https://doi.org/10.1016/j.enbuild.2026.117830), and [dormitory PCA-ANN/NSGA-III](https://doi.org/10.1016/j.apenergy.2021.117828) connect different surrogate outputs with Pareto selection. GAN augmentation in the gymnasium supplies RF training examples, while the facade GAN directly predicts performance fields. Splitting original physical cases before augmentation and independently simulating selected Pareto points can distinguish those roles.

The [Seoul floorplan-window case](https://doi.org/10.1016/j.buildenv.2026.115357) and [future-climate classroom design](https://doi.org/10.1016/j.jobe.2021.102904) add joint geometry and weather choices. A common weather-space-geometry matrix can keep each objective period, reference design, and selection weight explicit. [Daylight-system optimization](https://doi.org/10.1016/j.buildenv.2025.113921) and [flat-skylight coupling](https://doi.org/10.1016/j.enbuild.2025.116926) provide literature maps for these tests.

## Urban and computer-vision interfaces supply different boundaries

[Facade-room GIS mapping](https://doi.org/10.1016/j.buildenv.2026.114971) transfers 100 prototypes to about 29,000 facade planes. [BIM-GIS analysis](https://doi.org/10.1016/j.buildenv.2026.114376) connects indoor models and surroundings with room-level simulation and aperture proxies. Whole-neighborhood and real-room tests can retain facade orientation, obstructions, and window forms when measuring transfer.

[ShadeBench](https://doi.org/10.1145/3770855.3819044) supplies simulated multi-time shadows in the KDD AI for Sciences track; [ShadowTransfer](https://neurips.cc/virtual/2026/poster/139054) supplies human-verified shadow segmentation and geographic holdout in the NeurIPS Evaluations and Datasets track. Image, city, tile, time, and derived fold are different units. Indoor daylight comparisons can use these outdoor interfaces while evaluating the additional window-incidence and indoor-transport stages.

[VENI](https://openaccess.thecvf.com/content/CVPR2026/html/Walker_VENI_Variational_Encoder_for_Natural_Illumination_CVPR_2026_paper.html), [LiMo](https://arxiv.org/abs/2512.13597), [MVInverse](https://arxiv.org/abs/2512.21003), [GLOW](https://glow-inverse-rendering.github.io/), and [RadioGS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/58cbe393b4254da8966780a40d023c0b-Abstract-Conference.html) supply lighting priors, HDR probes, inverse attributes, and radiometric constraints. An interface experiment can fix geometry and materials to test the light estimate, then release each assumption separately. Exposure scale, camera response, optical material properties, and final lux provide identifiable error sources. [LightCity](https://23wjj.github.io/LightCity/) provides controlled synthetic lighting variation, and [Baguan-solar](https://arxiv.org/abs/2603.14845) provides outdoor weather-driven irradiance; each needs a distinct building-photometry conversion.

## Spectral outputs and human exposure retain their definitions

The [melanopsin-era review](https://doi.org/10.1016/j.tins.2013.10.004) and [CIE S 026/E:2018](https://doi.org/10.25039/s026.2018) describe receptor-weighted light quantities. [Glazing prototypes](https://doi.org/10.1016/j.buildenv.2026.114239) reduce 6,269 spectra to 25 profiles, with 70.1% average representative coverage, and compare energy, sDA, and an article-defined sCDA. [Nanjing nocturnal EDI mapping](https://doi.org/10.1016/j.buildenv.2026.114276) uses 652 spectral points at fourteen sites for artificial-light exposure.

Fixing geometry, weather, and photopic illuminance while varying glazing spectra would separate eye-level melanopic EDI, workplane visual metrics, and energy. Spectrum, plane, duration, and time of day then connect an optical measurement with a precisely defined exposure task.

## Two new DF interfaces connect correlated outputs with threshold evaluation

[MTL-Light](https://doi.org/10.3390/buildings16102025) chains Mean, Min, Max, and a continuous daylighting-depth target from 384 controlled office simulations. Intermediate training features use out-of-fold predictions, while independent testing uses outputs from trained preceding stages. A shared split and feature budget can compare independent targets, parallel multi-output learning, and chained prediction, including sensitivity to task order and upstream prediction error.

[The SegFormer DF preprint](https://arxiv.org/abs/2610.33737) combines BIM geometry with horizon/zenith obstruction encoding and sums per-window DF contributions before evaluation. Its validation includes 102 rooms from eighteen real building models with Radiance references, plus a separately reported ninety-room low-DF subset. Grouping by source building and reporting continuous DF, threshold-area error, and local threshold metrics would connect field prediction with the decisions it supports.


## From point predictions to layered validation and closed-loop daylight decisions

Recent work can be read through observation, representation, validation and action. Coordinate-conditioned HDR extends a fixed sensor to multiple target locations. Multimodal and temporal branches organize geometry, climate and operational states. Climate/person holdouts specify transfer units. Modular dimming and facial-feedback blinds connect predictions to actions.

Spring 2026 spatiotemporal prediction and distributed SVR dimming add temporal and deployment interfaces. CM-MTAN expands to residential modalities and performance targets in June. Cross-climate classrooms and occupant-feedback shading test distinct use conditions from August. Autumn HDR glare, person-held-out comfort and illuminance intervals emphasize location, individuals and uncertainty. The December Nizwa case organizes performance labels for subsequent decision support.

Retain both observation and evaluation units: HDR images, location pairs, time steps, dates, people and climates. Spatial interpolation, forecasting, cross-building, cross-climate and cross-person tasks require separate tests. Illuminance in lux, luminance in cd/m², DGP and subjective comfort labels retain their meanings; lighting-demand percentages retain baseline denominators.

A composable protocol fixes geometry, weather, optics and sensing budgets before evaluating representation errors, threshold events, ranking and final control states. Multi-task studies compare sharing, interval studies compare risk budgets, and controllers share waiting/action permissions. Resimulation, human feedback and measured electricity connect model improvements with building outcomes.


## Three stages from design selection to operating control

### Select the next designs under a fixed simulation budget

Reflector shapes, classroom geometry and envelopes provide explicit candidate spaces. The reflector workflow links position screening, shape sampling, surrogate ranking and confirmation; the classroom workflow turns Pareto screening into classification. An experiment can fix initial labels and subsequent simulator calls and track feasible improvements, TopK gains and coverage for regression ranking, classification and uncertainty sampling. Grouping related geometries into families makes selection on new shapes measurable.

### Return front quality to physical evaluators

MOBO-Envelope verifies complete fronts through multiple fidelity levels. Effective U-value in analytical search and annual EUI in external simulation have distinct definitions, as do the daylight proxy, sDA and ASE. Four result layers can be retained: objective values, rankings, feasibility and physically verified hypervolume. Equal reference points, constraints and simulator budgets, with additional sampling near thresholds, make the effect of surrogate acceleration on design choices observable.

### Connect prediction gains to actions and metered energy

The kinetic-louver work supplies multiple policies through one prediction interface. The office work supplies embedded inference,60-second feedback and lighting-circuit metering. NNMPC supplies chronological updating and linked thermal–lighting control. Together these offer experimental stages from simulated policy selection to operating control. Each stage can record available weather, occupancy, action interval, control zones, minimum illuminance and glare thresholds, linking offline accuracy with operating outcomes.

### Define transfer units across geometry, climate and time

Mall transfer emphasizes target labels, office-form modelling emphasizes task-specific regressors and neighborhood trees emphasize interfaces between predictions and constraints. Combined experiments can hold out geometric families, climates, seasons and occupied periods separately, reporting task errors, candidate rankings, feasibility and action gains. These results can guide the spatial and temporal scale of the next measurements.


## Layered comparisons from geometric representation to occupant exposure

### Match budgets for graph relations and geometric generalization

Graph surrogates explicitly encode windows, sensors and surface relations. The eCAADe study separates semantics, relational features, operators and transformations. Fix room-level splits and DF labels, then match tuning trials, grid density and training cost. Separate tests for rotation, uniform scale, aperture changes and sensor density can report error, run variance and inference time to evaluate representation value in new spaces.

### Organize design search through field calibration and coupled parameters

School, station and urban/facade studies connect geometry, transparent envelopes and thermal objectives. Keep typology surveys, field sites, simulated designs and learning samples as distinct units under shared weather and metric definitions. Compare independent/coupled sampling at equal budgets, physically verify selected fronts, and recalibrate new buildings. Search efficiency, verified front quality and transfer/calibration cost can then be assessed together.

### Connect subjective targets with physical measurements

Hospital classification, dual-aspect VR and real-sun experiments supply field feedback, controlled geometric experience and physical light/thermal exposure. They can share illuminance, location, time and participant identities while preserving each question's scale and target. Use grouped splits with nested selection/tuning, and retain display/HDR/sensor calibration plus full-scale eye spectra, visual field and radiant conditions. Evaluate physics, satisfaction, glare and cognition separately to compare multiple effects of a design.

### Evaluate physiological recognition and control interfaces by complete events

Dynamic glare replays simulation-derived stimuli and aligns EEG windows with intolerance behavior. The classroom experiment makes task, time and continuous variability explicit factors. Fix complete sessions, behavior definitions and evaluation times across optical histories, physiology and joint models. Window accuracy, event false alarms, lead time, action count and final satisfaction remain separate outcomes; a common controller tests operational value.

### Combine spectra, space and time into exposure protocols

Representative window spectra create different color/melanopic responses at matched spectral-average transmittance. Sapporo simulation adds gaze, depth, weather and season, while controlled pupil experiments separate luminance, CCT and mel-EDI. A unified protocol can retain incident spectra, window transmission, spatial transport, eye height, gaze and activity time before computing workplane metrics, eye-level m-EDI and duration coverage. Paired color, pupil, subjective and behavioral measurements support staged evaluation from design to occupant response.


## Computational comparisons from geometric screening to operational strategies

### Budget coverage and high-fidelity evaluation separately

Finite rectangular-window enumeration supplies an auditable design domain. Analytical screening reduces the shortlist before Radiance evaluation; learned surrogates can precede screening, refine it or rank its outputs. Use shared parameter domains, materials, weather and simulator-call budgets. Compare errors, optimum recall and physically feasible fronts. Retain candidate parameters and recalculated outputs before testing new skies, reflectance values and complete rooms.

### Cross geometry, constraint handling and search

Five-control-point fins expose continuous shapes, while fixed-WWR window comparisons control glazing area. Combine aperture topology, continuous profiles and area constraints with alternative penalties and selection rules. Simulator calls, repeated seeds, feasible fraction and front coverage define the budget protocol. Time generation and screening separately; hold out WWR, orientation, weather and material families as groups.

### Preserve trade-offs through spatial zones and metric identities

Lightwell placement and high-window/shelf combinations redistribute daylight between deep and window-adjacent zones. Report annual sDA, ASE, lighting energy and view-dependent glare individually before activity/zone aggregation. Preserve ASE exposure-area conventions, thresholds, decision weights and normalization. Show the feasible set, raw performance and preference rank together to support the next design iteration.

### Include occupancy schedules and action costs in control evaluation

Morning classes, solstice viewpoints and annual occupied sequences represent distinct test resolutions. Fix sensors, aperture bounds, materials and weather across static design, rule response and learned control. Record delay, actuation bounds, operating costs, residual glare and lighting demand on one timeline. Recalculate new views and weather to evaluate operational stability.

### Use spectral measurement as a transferable calibration layer

Electric-light measurements in the sports hall supply channel-calibration examples; glazing spectra and daylight define transfer conditions. Retain source spectra, points, eye height, gaze and instrument identities, with luminaire- and space-level holdouts. Evaluate illuminance, band-wise errors and melanopic quantities separately before adding daylight mixtures and new materials. Thermal records and optical measurements retain their own reference variables; retrofit outcomes use common simulation conditions.


## From transport parameters to daylight decision interfaces

### Lighting objectives enter the design parameter space

Continuous UGR connects evaluation with materials and emitters; Metric Saliency exposes metric-specific derivative rankings. Define physical ranges, observer positions and lighting needs, then use local derivatives to shortlist designs for matched-budget simulation. Background luminance, task illuminance, color and worst-view performance jointly define feasibility, linking parameter choices with use conditions.

### Sky representations connect radiometric scale and spatial distribution

Exposure brackets model the solar disk and dimmer clouds at different exposures before fusion restores dynamic range. Retain exposure, solid angles, orientation and light calibration while holding room geometry/materials fixed. Evaluate visual quality, relative radiometry and indoor illuminance/glare separately. Weather/time holdouts connect sky representations with design-performance rankings.

### Semantic priors and physical measurements update alternately

AIR supplies agent judgments about lights, uniform regions and materials to numerical fits with uncertainty. Evaluate decomposition under original and novel lighting while retaining facts and photo evidence separately. Building measurement can add absolute photometric references, glass transmission and calibrated camera response, using room/session holdouts and repeated runs to connect recovered scenes with verifiable lighting parameters.

### Probabilistic daylight forecasts enter the execution chain

Joint sky/index prediction preserves visual/numerical learning paths. Fix sensors, history, horizon and dataset version before scoring complete weather events, intervals and ramps. Supply identical ensembles to shading policies and log proposals, execution delays, illuminance and glare violations. This connects forecast quality, control robustness and actuation budgets through one measurable workflow.


## From sky states to editable indoor sources

### Organize representations by spatial scale

Far-field maps, depth panoramas and local area emitters expose direction, distance and source extent. Fix room geometry/materials and share measurement points near windows and deep indoors. Vary distance, area and angular profiles while recording illuminance, directional luminance and shadows. Semantic light identities additionally support sequential changes and energy checks.

### Carry measurement conditions into HDR evaluation

Exposure, response, noise and clipping precede radiance reconstruction and transport. Retain linear observations in unclipped regions, score highlight energy/quantiles/position separately, and rerender fixed geometry/materials. Absolute photometric references connect map quality and source parameters to indoor illuminance. Image, depth and lighting metrics retain their individual definitions.

### Preserve weather events and acquisition sources

Co-located cameras share clouds, panorama crops share sources, and consecutive views share scene properties. Group source scenes, panoramas, sessions or full weather days before making crops and sequences. SIRTA GHI and SKIPP’D PV retain their own targets and sampling intervals; align actual minutes before comparing multimodal fusion.

### Evaluate predictive information through realized actions

Supply probabilistic sky samples to a common window/room system. Fix horizons, simulation calls and actuation delay; compare calibration, illuminance compliance, glare violations and shading actions. Cross planning, expertise skills, tools and verification in scene fitting, preserving images and physical responses after each revision. This joins measurement, reusable experience and final design/operation decisions.
