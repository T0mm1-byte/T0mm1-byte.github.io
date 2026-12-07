---
title: Srdnlen PostCC Lessons
summary: Slides for Srdnlen's PostCC program, where I teach side-channel attacks and fault injection to the rest of the team.
date: '2026-12-07'
status: Ongoing
repo: https://github.com/T0mm1-byte/Srdnlen_PostCC_lessons
---

What is the Srdnlen PostCC Program? "PostCC" means "Post Cyber Challenge". Cyber Challenge is an Italian project that involves universities across the country that each year have to select 20 students to train in CTF for three months and then have them compete for the glory. In many universities CTF teams are born from students who participated in this project. Srdnlen is one of those. Its PostCC program aims to continue the training with this formula: each member of the team must delve into a topic, make a presentation about it and then explain it to the other members.

As the hardware specialist of the team I will obviously talk about Side-Channel Attacks and Fault Injection. The slides are made by Claude (no reason to hide it, it was still very hard to make it do them as I wanted) and will be about the topics covered in the first Jupyter notebooks of NewAE guide for ChipWhisperer and in "The Hardware Hacker Handbook" so nothing crazy. If the program continues for years I'll talk about more advanced concepts.

## Lessons

### Lesson 1: Breaking AES using Side-Channel Attacks

<a href="/slides/postcc/side-channel-attacks-on-aes.pdf"><img src="/images/postcc/lesson-1.jpg" alt="Title slide: Breaking AES using Side-Channel Attacks" width="1280" height="720" loading="lazy"></a>

From what a side channel is and how power traces are captured, through the structure of AES, to DPA and CPA on the first and last round. It then extends the attack to AES-192/256 and T-table implementations, and ends with noise, jitter and trace alignment (SAD and DTW).

[Slides (PDF, 25 pages)](/slides/postcc/side-channel-attacks-on-aes.pdf)
