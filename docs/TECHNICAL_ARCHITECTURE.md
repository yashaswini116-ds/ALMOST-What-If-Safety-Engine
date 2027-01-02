
# ALMOST – Technical Architecture

## 1. Input Layer
Accepts uploaded factory videos or CCTV footage
for safety analysis.

## 2. Computer Vision Layer
Uses OpenCV and YOLO to detect and track:
- Workers
- Forklifts
- Other relevant objects

## 3. Risk Analysis Engine
Analyses:
- Distance between detected objects
- Relative movement
- Movement direction
- Safety-zone entry
- Duration of risky interactions

Potential incidents are flagged for human review.

## 4. Safety Memory
Stores reviewed incidents, timestamps, locations,
risk indicators and corrective actions.

## 5. Safety Debt Score
Calculates an indicative cumulative risk score
using repeated incidents, severity, exposure
and unresolved corrective actions.

## 6. What-If Simulation Engine
Allows users to compare alternative scenarios,
such as reduced vehicle speed or changed paths.

## 7. AI Investigation Layer
Helps summarise incidents and generate
explanations and recommendations.

## 8. Dashboard
Built using Streamlit and Plotly.

Displays:
- Incident history
- Risk trends
- Safety Debt Score
- Factory risk visualisations
- What-If simulation results

## 9. Proposed Technology Stack
- Python
- OpenCV
- YOLO
- SQLite
- Streamlit
- Plotly

## 10. Human Review
Potential near-misses and AI-generated
recommendations must be reviewed by a human.
