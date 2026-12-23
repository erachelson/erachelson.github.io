---
layout: default
title: Projects
description: From autonomous gliders and satellites to power networks, autopilots and robots.
redirect_from:
  - /applications
  - /applications.html
---
# Projects

I like applications that challenge my comfort zone. They keep my research honest, and they often raise the best questions. Here are five stories, then the full gallery.

### Teaching a glider to find its own energy

**The problem.** A glider has no engine: everything it needs to stay up has to come from the air. Rising air is invisible, noisy and always moving.

**The idea.** Rather than model the atmosphere, let the aircraft learn online how to steer from what it feels.

**What came out.** In simulation, the [learning glider](https://arxiv.org/abs/1707.05668) exploited updrafts and stayed in the air longer. It also left us with a harder question: how do you plan when the world changes as you go? That became a [NeurIPS paper](https://arxiv.org/abs/1904.10090).

The idea came from my own paragliding. I never got to fly alongside an autonomous glider, but I'd still love to.

*With Erwan Lecarpentier and ONERA.*

### Riding out a gust

**The problem.** When a wing meets a vortex, its lift changes violently within moments. Simulating this accurately is expensive, so learning by trial and error is too.

**The idea.** Let an agent learn how to pitch the wing, using only what could be measured on board.

**What came out.** Controllers that [cope with gusts from onboard measurements](https://doi.org/10.1017/dce.2024.38) and, in simulation, [cut the disturbance by more than 80%](https://doi.org/10.1017/jfm.2025.10875). We also looked at *how* they do it, and learned some physics along the way (Journal of Fluid Mechanics, 2025).

*With Brice Martin, Sandrine Berger, Thierry Jardin and Michaël Bauerheim.*

### Teaching a solver to make better choices

**The problem.** Energy companies solve huge optimization problems on a regular basis. Solvers split them into smaller ones, and the order of the splits makes a big difference to the time it takes.

**The idea.** Treat each split as a decision, and learn from experience which ones pay off.

**What came out.** A [simple, principled formulation](https://arxiv.org/abs/2510.19348) that opens the problem to standard reinforcement learning tools. Our agent outperformed earlier reinforcement learning approaches on four standard benchmarks (NeurIPS 2025).

The next step was an agent that [learns to plan ahead](https://abfariah.github.io/publication/planbb) (AAAI 2026). To our knowledge, it is the first reinforcement learning approach to outperform an agent trained to imitate an expert strategy, which had long been the method to beat.

*With Paul Strang, EDF R&D and CNAM.*

### Trying to break an autopilot

**The problem.** Before a flight control system is trusted, you want to find the rare situations where it might fail. Testing by hand can miss them.

**The idea.** Train an agent to be curious, and reward it for finding failures that differ from each other.

**What came out.** A method [tried on a realistic R&D flight control system](https://hal.science/hal-04774965v1), and [new ways to explore](https://arxiv.org/abs/2406.10127) that are useful well beyond testing (NeurIPS 2024).

*With Paul-Antoine Le Tolguenec and Airbus.*

### Learning from human hands

**The problem.** Robot demonstrations are slow and costly to collect. People, meanwhile, use their hands all day long.

**The idea.** Use video filmed from a person's point of view to help a robot learn.

**What I learned.** Joining Hub took me from reinforcement learning to robotics in a few weeks. I had to get to grips with the whole chain: kinematics, hardware, data, and the vision-language-action models that turn images and instructions into movement. I came away with a much better sense of where the hard parts are, and many come before any learning starts.

*With the team at Hub.*

---

### Gallery

In no particular order.

<table>
  <tr>
    <td style="text-align: center;"><img src="/assets/images/mobile_manipulator.svg" alt="Illustration of a mobile manipulator" height="100"></td>
    <td>
<b>Robot learning from egocentric video</b><br/>
ML, Robotics<br/>
Partner: <a href="https://hub.xyz/">Hub</a>
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><img src="/assets/images/thermal_soaring.jpg" alt="" height="100"></td>
    <td>
<b>Autonomous glider control and planning</b><br/>
RL<br/>
Student: Erwan Lecarpentier (2020)<br/>
Partners: <img src="/assets/images/isae.jpg" alt="ISAE-SUPAERO" height="30"> <img src="/assets/images/onera.jpg" alt="ONERA" height="30">
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><img src="/assets/images/iboat-3.jpg" alt="" height="100"></td>
    <td>
<b>Autonomous boat control and planning</b><br/>
RL<br/>
Students: Paul Barde, Tristan Karch (2018)<br/>
Partners: <img src="/assets/images/isae.jpg" alt="ISAE-SUPAERO" height="30">
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><img src="/assets/images/satellite.jpg" alt="" height="100"></td>
    <td>
<b>Earth observation satellite scheduling</b><br/>
OR and RL<br/>
Students: Timothée Jammot (2024), Mehdi Zouitine (2025)<br/>
Partners: <img src="/assets/images/isae.jpg" alt="ISAE-SUPAERO" height="30"> <img src="/assets/images/irt.png" alt="IRT Saint Exupéry" height="30">
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><img src="/assets/images/constellation.jpg" alt="" height="100"></td>
    <td>
<b>Telecommunication routing in satellite constellations</b><br/>
OR<br/>
Student: François Lamothe (2021)<br/>
Partners: <img src="/assets/images/isae.jpg" alt="ISAE-SUPAERO" height="30"> <img src="/assets/images/tas.png" alt="Thales Alenia Space" height="30"> <img src="/assets/images/cnes.png" alt="CNES" height="30">
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><img src="/assets/images/powerplant.png" alt="" height="100"></td>
    <td>
<b>Power network scheduling</b><br/>
OR and RL<br/>
Student: Paul Strang (2026)<br/>
Partners: <img src="/assets/images/isae.jpg" alt="ISAE-SUPAERO" height="30"> <img src="/assets/images/edf.png" alt="EDF" height="30"> <img src="/assets/images/cnam.png" alt="CNAM" height="30">
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><img src="/assets/images/cockpit.jpg" alt="" height="100"></td>
    <td>
<b>Autopilot stress testing</b><br/>
RL<br/>
Student: Paul-Antoine Le Tolguenec (2025)<br/>
Partners: <img src="/assets/images/isae.jpg" alt="ISAE-SUPAERO" height="30"> <img src="/assets/images/airbus.png" alt="Airbus" height="30">
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><img src="/assets/images/airport.jpg" alt="" height="100"></td>
    <td>
<b>Aircraft landing schedules</b><br/>
OR and RL<br/>
Student: Sana Ikli (2021)<br/>
Partners: <img src="/assets/images/isae.jpg" alt="ISAE-SUPAERO" height="30"> <img src="/assets/images/enac.jpeg" alt="ENAC" height="30">
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><img src="/assets/images/plane_wing.jpg" alt="" height="100"></td>
    <td>
<b>Aircraft structural load forecasting</b><br/>
ML<br/>
Student: Ankit Chiplunkar (2016)<br/>
Partners: <img src="/assets/images/isae.jpg" alt="ISAE-SUPAERO" height="30"> <img src="/assets/images/airbus.png" alt="Airbus" height="30">
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><img src="/assets/images/motion_planning.png" alt="" height="100"></td>
    <td>
<b>Robotic navigation</b><br/>
RL<br/>
Student: Hedwin Bonnavaud (2025)<br/>
Partners: <img src="/assets/images/isae.jpg" alt="ISAE-SUPAERO" height="30"> <img src="/assets/images/onera.jpg" alt="ONERA" height="30"> <img src="/assets/images/aid.png" alt="AID" height="30">
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><img src="/assets/images/cancer.jpeg" alt="" height="100"></td>
    <td>
<b>Cancer treatment</b><br/>
RL<br/>
Student: Alexandre Bertin (ongoing)<br/>
Partners: <img src="/assets/images/isae.jpg" alt="ISAE-SUPAERO" height="30"> <img src="/assets/images/crct.png" alt="CRCT" height="30">
    </td>
  </tr>
  <tr>
    <td style="text-align: center;"><img src="/assets/images/fluid.png" alt="" height="100"></td>
    <td>
<b>Fluid flow control</b><br/>
RL<br/>
Students: Sandrine Berger (2023), Brice Martin (2024)<br/>
Partners: <img src="/assets/images/isae.jpg" alt="ISAE-SUPAERO" height="30">
    </td>
  </tr>
</table>
