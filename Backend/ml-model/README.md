# ML Model - Supply Suggestions

This directory is a placeholder for the Machine Learning model that will suggest supplies for pool servicing jobs.

## Future Implementation

The ML model will analyze:
- Job type
- Historical supply usage
- Customer pool specifications
- Seasonal factors
- Previous job patterns

And provide intelligent supply recommendations to employees before they start their jobs.

## Current Status

Currently, the app uses a simple rule-based placeholder for supply suggestions. This can be replaced with a Python/Node.js ML service in the future.

## Integration Points

The ML service should expose an API endpoint that:
- Accepts job details (job type, customer info, etc.)
- Returns suggested supplies as a JSON array
- Can be called from the React Native app
