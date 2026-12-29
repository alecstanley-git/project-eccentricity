# PHS3350 Summer Project
 
 > [!note] Project Info
 > **Spin-Orbit Misalignments of Hot Jupiters around Old Stars**
 > Supervisor: Dr. Evgeni Grishin ([eugeneg88](https://github.com/eugeneg88))
 > Period: Summer A 2026/27

## Current Tasks
- [x] Set up Slack
- [x] Replicate Evgeni's plots using his GitHub code
- [x] Research Wu & Murray 2003.
- [ ] Look into code improvements - dissipation

### 05/11/26 - Preliminary Preparation and Research

- Prior to today, I had a look at Prof Tremaine's Celestial Mechanics I lecture as well as a paper ([Eccentric Kozai-Lidov Effect](../references/1601.07175v1.pdf)). I also played around a little with `REBOUND` in both Python and C to get a feel of how to use it.
- Yesterday I met with Evgeni and we discussed more of what I would be working on. He suggested a project title of "Spin-Orbit Misalignments of Hot Jupiters around Old Stars" which I submitted to the enrolment form.
- From now until most of the rest of November, Evgeni is on leave and I have exams, so we agreed to lower expectations until then. Meanwhile, if I have time and definitely after exams I will be:
  - Working on understanding Evgeni's code `SecuLab` which I forked. So far I have not changed anything except its overall file structure so I can package and run it using `uv`, my chosen Python environment manager.
    - I will probably end up starting with a full rewrite of his code. My initial idea is to design an object-oriented version of it that replicates its behaviour, then profile it and rewrite the bottlenecks in C++ (likely the integration loop) or even possibly Rust if I have the time or want to take this opportunity to learn.
  - Research into misaligned hot Jupiter orbits ([Wu & Murray 2003](../references/wumurray2003.pdf)).

### 17/11/26 - Wu & Murray

- Today marks the final day of exams for my second semester and the day I can start really attacking this research.
- I will start by reading and taking notes on Wu & Murray.
- Today Evgeni also gave me his latest Seculab code to replicate the Wu & Murray plots for HD80606b.
- I have also set up a proper environment for me to start my code rewrite.

### 29/11/26 (End Week 3) - Further Reading

- This week I read and took notes on Wu & Murray's research paper. I found it to be brief and straight forward and the main equations used were sourced from a different paper.
- I also continued looking into how Evgeni's code worked, using AI to make a large visual map of the codebase, which helped very much.
- I have a clearer perspective on the task at hand and will begin the code next week.

### 06/12/26 (End Week 4) - Halfway to Replicating

- This week I have been continuing work on the code rewrite. It's taken me a while to explore the code, match up which functions relate to what theory, and so on.
- As of today I have built a program which can simulate the evolution of two secular orbits with quadrupole and octupole effects.
- I expect the remainder of this component to be quick, since all the groundwork is laid and the rest is mostly a matter of copying what Evgeni has already done by simply adding lines to add the different physical effects.
- This week about 10 hours was altogether spent getting to this point.

### 27/12/26 (End Week 7) - Replication agreeing to within 1%

- I have now been able to model HD80606 as per Evgeni's code to agreement within 1% (determined when the planet's semimajor axis hits 2 au).
- My code now also includes back-reaction for the outer orbit, short range effects, single averaging correction, and Evgeni's tidal dissipation.
- I have spent nearly 20 hours reaching this point, and this could have been completed earlier in the month but other commitments ended up taking more of my time. Nevertheless, the time frame so far leaves me with plenty of time to start going beyond the original scope of Evgeni's work.
- I will start to look into implementing full dissipation and looking into ways in which my current code could be improved. Something else I want to do is to better document my code, probably using something like `pydocs` at least, and I want to be able to reference all my code with respect to the original papers the physics comes from. Evgeni does a decent job of this already.
