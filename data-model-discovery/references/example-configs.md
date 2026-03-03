# Example Configurations

These are preset configurations users can reference by name instead of manually toggling each option.

## Quick Scan
Fast overview for getting oriented with an unfamiliar schema.

```yaml
sections:
  executive_summary: true
  entity_catalog: true
  relationship_map: true
  data_dictionary: false
  business_rules: false
  enum_glossary: false
  data_flow_narrative: false
  gap_analysis: false
  security_sensitivity: false
  recommendations: false
  mermaid_diagrams: true
analysis_depth: descriptive
naming_convention: business_friendly
grouping_strategy: domain
output_style: business
```

## Full Technical Audit
Comprehensive documentation for architects and senior engineers.

```yaml
sections:
  executive_summary: true
  entity_catalog: true
  relationship_map: true
  data_dictionary: true
  business_rules: true
  enum_glossary: true
  data_flow_narrative: true
  gap_analysis: true
  security_sensitivity: true
  recommendations: true
  mermaid_diagrams: true
analysis_depth: advisory
naming_convention: both
grouping_strategy: dependency
output_style: technical
```

## Stakeholder Briefing
Non-technical summary for business stakeholders, PMs, or executives.

```yaml
sections:
  executive_summary: true
  entity_catalog: true
  relationship_map: true
  data_dictionary: false
  business_rules: true
  enum_glossary: true
  data_flow_narrative: true
  gap_analysis: false
  security_sensitivity: false
  recommendations: false
  mermaid_diagrams: true
analysis_depth: analytical
naming_convention: business_friendly
grouping_strategy: domain
output_style: business
```

## Onboarding Doc
For new developers joining a team and needing to understand the data layer quickly.

```yaml
sections:
  executive_summary: true
  entity_catalog: true
  relationship_map: true
  data_dictionary: true
  business_rules: true
  enum_glossary: true
  data_flow_narrative: true
  gap_analysis: false
  security_sensitivity: false
  recommendations: false
  mermaid_diagrams: true
analysis_depth: analytical
naming_convention: both
grouping_strategy: domain
output_style: hybrid
```

## Compliance Review
Focused on data sensitivity and regulatory implications.

```yaml
sections:
  executive_summary: true
  entity_catalog: true
  relationship_map: false
  data_dictionary: true
  business_rules: true
  enum_glossary: false
  data_flow_narrative: false
  gap_analysis: true
  security_sensitivity: true
  recommendations: true
  mermaid_diagrams: false
analysis_depth: advisory
naming_convention: both
grouping_strategy: domain
output_style: hybrid
```

## Usage

Users can reference these presets by name:
- "Use the Quick Scan preset"
- "Run a Full Technical Audit on this schema"
- "Generate a Stakeholder Briefing"

Or mix and match: "Use the Onboarding Doc preset but also include gap analysis and recommendations."
