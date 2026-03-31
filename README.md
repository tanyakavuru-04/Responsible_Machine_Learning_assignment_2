# Governance Memo - COMPAS Replacement Model

**To:** Court Auditor<br>
**Subject:** Model Behavior, Limitations, and Monitoring Recommendations

Based on the analysis using SHAP, LIME, and counterfactual explanations, I observed that the model’s predictions are mainly influenced by a small set of features, especially **priors_count**, **age**, and **charge degree**. Individuals with a higher number of prior offenses and younger age are consistently predicted as higher risk. This pattern appeared across both SHAP and LIME, which suggests that the model is relying on logically relevant factors rather than random patterns. It also indicates that the model behavior is somewhat consistent across different explanation techniques.

SHAP provided clear and consistent explanations across the dataset, making it easier to understand both global feature importance and individual predictions. In contrast, LIME was helpful for explaining specific cases but showed some variability depending on how the local data was sampled. While both methods generally agreed on the most important features, the differences between them indicate that explanation methods are approximations and should be interpreted with caution, especially in high-stakes settings.

The counterfactual analysis showed that predictions can often be flipped by changing features like prior offenses or age. This helps in understanding how sensitive the model is, but not all suggested changes are realistic or actionable in real-world settings. For example, age cannot be changed, and reducing prior offenses is not always immediately feasible.

Another important observation is the potential for indirect bias. Even if sensitive features like race are not directly used in the model, other variables may still act as proxies. This raises fairness concerns that need to be carefully monitored.

Based on these findings, I recommend regular monitoring of the model’s performance across different demographic groups. It is also important to audit feature importance over time and use multiple explanation methods to ensure consistency. Finally, the model should be periodically retrained and evaluated to maintain accuracy, fairness, and reliability in real-world use.
