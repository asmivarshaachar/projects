# GlucoTwin: Health Digital Twin Concept

My solo entry (team "Uno") in the **Happiest Health Digital Twin Challenge 2026** on Unstop, October 2026.

[![Watch the GlucoTwin video](https://img.youtube.com/vi/-KZf1KlB5NU/hqdefault.jpg)](https://youtu.be/-KZf1KlB5NU)

▶️ [Watch the GlucoTwin video on YouTube](https://youtu.be/-KZf1KlB5NU)

## The idea

India has about 101 million people with diabetes and 136 million with prediabetes (ICMR-INDIAB, 2023). For people with prediabetes, repeated glucose spikes after meals are an early warning sign, but a doctor sees them only a few times a year.

GlucoTwin is a concept for a **digital twin of each patient**: a virtual copy built from their health record and live data from a glucose sensor, a smartwatch and a meal log. It would:

1. **Mirror** each patient using their health record and live sensor data
2. **Warn** a doctor 2 hours before glucose is likely to cross 140 mg/dL
3. **Explain** each alert in plain words, e.g. "large lunch · short sleep · low activity"
4. **Simulate what-ifs**, e.g. how a 15-minute walk after lunch would change the expected peak

## System design

![GlucoTwin architecture](architecture.png)

Data flows from four sources (glucose sensor, smartwatch, meal log and health record) into a combined timeline. A personal twin model and a prediction model then produce alerts, reasons and what-if results, shown on a doctor's dashboard.
