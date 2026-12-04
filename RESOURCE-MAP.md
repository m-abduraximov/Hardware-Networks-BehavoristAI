[🏠 Start here](03-Study-guide/00-Start-Here.md) · [README](README.md)

# Resource map – where each topic is taught and tested

*Team DeepThink · updated for the Stage 3 final Markdown content (v3.0, 25 November 2026)*

The Markdown chapters in `03-Study-guide/` are the shared foundation. The table shows, for every major topic, where it is used in the Study Guide, the Test Bank, the PPT slides and the video tutorials. **—** means that the topic was deliberately not selected for that medium (it is covered in the guide and test bank instead).

**Resources referred to**

- **Guide:** the chapter files in `03-Study-guide/` (section, activity and figure numbers are the same as in Study Guide V1.0).
- **TB:** [04-Test-bank/Test-Bank.md](04-Test-bank/Test-Bank.md), questions Q1–Q97.
- **PPT:** `DeepThink_Stage3_FinalPPT` (final deck): opening question (slide 2), Level 1 · Hardware (slides 5–13), Level 2 · Networks (slides 14–22), Level 3 · Behaviorist AI (slides 23–31), finale (slide 32) and next missions (slide 33). Submitted under the PPT Slides assignment; not stored in this repository.
- **Video:** four MP4 tutorials submitted under the Video Tutorials assignment, not stored in this repository: **V01** *Inside the Machine: How a Computer Runs a Program* (7:08), **V02** *How Devices Talk: Addresses, Packets and Protocols* (8:56), **V03** *Robots That Act Before They Think: Behaviorist AI* (7:18), **V04** *One Robot, Three Ideas: Sense, Decide, Act* (6:30).

Slide numbers refer to the final deck. Video times show where the topic starts in the final videos.

## Chapter 1 – Hardware

| Topic (Markdown section) | Guide: activities and figures | Test Bank | PPT slides | Video |
|---|---|---|---|---|
| Computer subsystems (1.1) | Activity 1; Fig. 1.1–1.3 | Q22 | Slide 6 (three subsystems) | V01 (0:29) |
| CPU: ALU, registers, control unit (1.2) | Activity 2; Fig. 1.4–1.13 | Q1–Q3, Q23 |Slide 7 (ALU, registers, control unit; PC vs IR) | V01 (1:30) |
| Main memory, RAM/ROM, cache (1.3) | Activity 3; Fig. 1.14–1.19 | Q4–Q6, Q26, Q28, Q45 | Slide 8 (addresses, values, memory hierarchy) | V01 (2:35) |
| Input/output and storage (1.4) | Activity 4; Fig. 1.20–1.25 | Q7, Q8, Q28, Q45 |Slides 6 and 8 | V01 (0:29, 3:10) |
| Buses and I/O controllers (1.5) | Activity 5; Fig. 1.26–1.27 | Q9, Q27, Q44 | Slide 9 (three buses) | V01 (3:39) |
| Stored program and fetch–decode–execute (1.6) | Activity 6; Optional CPU simulator lab (new); Fig. 1.28–1.31 | Q11, Q24, Q25, Q44 | Slide 10 (Be the CPU) | V01 (program and trace, 4:21–6:25) | 
| Sensors, sampling and noise (1.7.1) | Activities 7–8; Fig. 1.32–1.33 | Q12–Q14, Q18, Q21, Q29, Q30, Q33, Q38, Q49 | Slide 11 (ultrasonic sensor) | V04 (0:33) |
| Actuators, PWM, H-bridge (1.7.2) | Activities 9–10; Fig. 1.34–1.35 | Q10, Q19, Q32, Q39, Q40, Q42, Q46, Q49 |Slide 11 (motor driver: PWM and H-bridge) | V04 (0:33) |
| Microcontrollers, setup()/loop() (1.7.3) | Fig. 1.36–1.37 | Q15, Q20, Q31, Q34, Q41, Q48 | Slide 11 (microcontroller) | V04 (0:33) |
| Sense–decide–act loop (1.7.4) | Fig. 1.38 | Q37, Q48 | Slide 11 (sense → decide → act) | V04 (1:15) |
| Echo time → distance; robot program (1.7.5) | Activities 11–13; Fig. 1.39 | Q16, Q17, Q35, Q36, Q43, Q47 | Slides 12–13 (formula; 2915 µs ≈ 50 cm; spot the error) | V04 (echo math 1:36; Pause & Predict 2:33 and 3:01) |

## Chapter 2 – Networks

| Topic (Markdown section) | Guide: activities and figures | Test Bank | PPT slides | Video |
|---|---|---|---|---|
| Network types (2.1.1) | Quick check 1; Fig. 2.1 | Q50, Q51, Q61 | Networks dive (slides 14–22) | V02 |
| Media and devices (2.1.2–2.1.3) | Quick checks 2–3; Fig. 2.2–2.3 | Q52, Q62, Q71 | Networks dive (slides 14–22) | V02 |
| Architecture, OSI and TCP/IP layers (2.2) | Quick check 4; Fig. 2.4–2.5 | Q53, Q63 | Networks dive (slides 14–22) | V02 |
| Internet, protocols, TCP/UDP, packets (2.3.1–2.3.2) | Quick checks 5 and "Internet vs Web"; Fig. 2.6 | Q54, Q55, Q64, Q65, Q72 | Slide 17 | V02 (2:23) |
| IP addresses, DHCP, domains, DNS (2.3.3–2.3.4) | Quick checks 6–7; Fig. 2.7–2.8 | Q56, Q57, Q66–Q68, Q73 | Networks dive (slides 14–22) | V02 (addresses) |
| Routing and servers (2.3.5–2.3.6) | Quick checks 8–9; Fig. 2.9 | Q58, Q60, Q69 | Networks dive (slides 14–22) | V02 |
| **Network Lab** (new in Stage 3, end of 2.3) | Lab with terminal commands and expected results | Q73 (DNS, IP addresses and routing, in writing) | — (new in Stage 3) | — (new in Stage 3) |
| Security: firewall, privacy, authentication, integrity, non-repudiation (2.4) | Quick check 10; Fig. 2.10 | Q59, Q70, Q74 | Networks dive (slides 14–22) | — |
| Rover's message through the layers (2.5) | Mission question; Fig. 2.11 | Q73 | Finale (slide 32) | V02, V04 |

## Chapter 3 – Behaviorist AI

| Topic (Markdown section) | Guide: activities and figures | Test Bank | PPT slides | Video |
|---|---|---|---|---|
| Behaviorism: Pavlov and Skinner (3.1) | Activity 1.1; Fig. 3.1–3.4 | Q75–Q77, Q85, Q95 |Slides 24–25 | V03 (0:26) |
| Reactive agents, sense–act loop, ultrasonic sensor (3.2) | Activity 2.1 (paper + Python); Fig. 3.5–3.8 | Q78, Q79, Q86, Q87 |Slide 26 | V03 (2:26), V04 (1:36) |
| Behavior rules, priorities, hysteresis (3.3) | Activity 3.1; Python program in 3.3.5; Fig. 3.9–3.10 | Q80, Q81, Q88–Q90, Q96 |Slide 27 | V03 (3:25) |
| Brooks's subsumption architecture (3.4) | Activity 4.1; Fig. 3.11–3.13 | Q82, Q91 | Slide 28 | V03 (4:24) |
| Case study: hardware + network + behavior, local safety (3.5) | Activities 5.1–5.2; Python trace in 3.5.8; Fig. 3.14–3.15 | Q83, Q92, Q93, Q97 | Slide 2 (opening question), slides 29 and 31, slide 32 (finale) | V04 (3:38–6:14) |
| Reinforcement learning, limits, ethics (3.6) | Activities 6.1 (Corner Trap) and 6.2; Fig. 3.16–3.17 | Q84, Q94, Q97 | Slide 30 (limits, corner trap, RL, hybrid AI, ethics) | V03 (5:22) |
| Review and final design challenge (3.7) | Final Challenge; Fig. 3.18 | Q97 | Slide 33 (next missions) | — |
## Shared examples that must stay identical

| Example | Value used everywhere | Where it appears |
|---|---|---|
| Echo time → distance | 1166 µs → 20 cm (343 m/s × 0.001166 s ÷ 2); shortcut ÷ 58 | Guide 1.7.5 and Activity 12, Section 3.2 Check yourself, Chapter 3 Quiz MC 3; TB Q16, Q87; V04 |
| Second echo example | 2332 µs → 40 cm; 2915 µs ≈ 50 cm | Guide Activity 11; TB Q35; slides 12–13 |
| Rover's speed and reaction distance | 0.3 m/s; 50 ms on the robot → 1.5 cm; 0.2 s Wi-Fi → 6 cm; 1 s → 30 cm | Guide 1.7.1, 1.7.4, 3.5.7; TB Q92, Q97; slide 29; V02 (6:11), V04 (3:38) | |
| CPU program | LOAD 5, LOAD 3, ADD, STORE at 20, HALT → 8 | Guide 1.6.3, Activity 6, CPU lab; TB Q44; V01 |
| Priority convention | Rank 1 = highest priority (Avoid) | Guide 3.3; TB Q80, Q88; Behaviorist AI dive |
| PWM | average voltage = duty cycle × supply; speed is *not exactly* proportional | Guide 1.7.2, Activity 10; TB Q10, Q46 |

