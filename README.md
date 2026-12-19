Bankfull Hydraulic Geometry — Interactive ML & NSGA-II GUI
Standalone browser-based decision support interface accompanying the manuscript:

Machine Learning-Driven Multi-Objective Optimization and Mechanistic Interpretability of Bankfull Hydraulic Geometry in Alluvial Channels

No backend server or Python installation is required. The interface embeds a compact 140-anchor RBF Kernel Ridge Regression (KRR-RBF) surrogate trained on the verified cleaned dataset (N = 684 alluvial river reaches; gamma = 2.5, alpha = 5e-4).

Included Modules
Live Predictor: Interactive log10 sliders for dimensionless discharge ($\tilde{Q}$), bed slope ($S$), and grain size ($D^$), four regime presets (Sand-Bed, Gravel-Bed, Steep Cobble, Lowland Sand), proportional bankfull cross-section SVG, live algebraic closure check ($\tilde{H} \cdot S / D^$), scour-risk classification ($\tau^*_c = 0.047$), and local sensitivity deltas.
NSGA-II Pareto Explorer: Interactive objective-weight sliders ($w_1, w_2, w_3$) comparing Table 5 Sand-Bed ($D^* = 10$) and Gravel-Bed ($D^* = 500$) benchmark designs.
Benchmarks & LOCO-CV: Random-split vs. 5-fold GroupKFold performance (N = 684 vs. N = 524) and 7-campaign Leave-One-Campaign-Out validation for dimensionless shear velocity ($\tilde{u}$).
Clean XAI: Leakage-free permutation feature importance rankings derived strictly from independent physical controls.
Quick Deployment on GitHub Pages
Create a new public repository on GitHub (e.g., hydraulic-geometry-gui).
Upload index.html and README.md to the repository root (main branch).
Go to Settings → Pages, select Deploy from a branch → main / / (root), and click Save.
Your live link will appear within ~1 minute at https://<your-username>.github.io/<repo-name>/.
Surrogate Validation Summary (Full Dataset N = 684)
$\tilde{B}$: $R^2 = 0.9140$ (RMSE = 0.1826 log10)
$\tilde{H}$: $R^2 = 0.8785$ (RMSE = 0.1370 log10)
$\tau^*_{bf}$ (independent): $R^2 = 0.9698$ (RMSE = 0.1353 log10)
License
Provided as research supplementary material. Please cite the accompanying manuscript when using this tool.
