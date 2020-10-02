# Configurations
Since servicemap-ui is in use for multiple organizations we have multiple feature that can be activated by environment variables. Here you can find out what different configurations can be set and how they affect servicemap-ui.

## Environment variables:

| Variable  | Default | Description | 
|---|---|---|
| FEEDBACK_IS_PUBLISHED | true | Defines if feedback form should have `can_be_published` field. If set to false form will always send `can_be_published` as `false` | 
| USE_PTV_ACCESSIBILITY_API | false | Defines if accessibility sentences are set to fetch from PTV API or not. Requires that `ACCESSIBILITY_SENTENCE_API` is also set to point to PTV API. |
| REITTIOPAS_URL | `https://reittiopas.hsl.fi/reitti/` | Root URL for Journey Planner used for creating Journey Planner links for location page.  |