<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg" />
    <img alt="Foliage Labs: real places, and how their plants grow over decades. Built from real specimens, checked against photographs, with AI at every step." src="assets/hero-light.svg" width="100%" />
  </picture>
</p>

A small team that builds with AI at every step. We simulate real places and how their plants grow over decades. Our renderer has to match photographs of those places, not just look plausible. And we're building a library of real species from real specimens: leaves cut from herbarium sheets, bark from field photos, measured traits from botanical data.

We're a small team, and we can take this on because AI runs through every step of how we work. That means more than AI writing code. Agents do much of the engineering, research and data processing. Some jobs need the same judgement thousands of times, like choosing reference photos or checking each leaf cut from a herbarium sheet. For those we train our own models on our own decisions, and a model takes over only once it does the job as well as we do. Every failure becomes a rule or a check, so we can move fast without cutting corners.

## What we're building

<table>
  <tr>
    <td width="50%" valign="top">
      <p>
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/icons/simulation-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="assets/icons/simulation-light.svg" />
          <img alt="" src="assets/icons/simulation-light.svg" width="38" height="38" />
        </picture>
      </p>
      <p><strong>Real-world nature simulation</strong></p>
      <p>Real places, at real dates and times, simulated over decades and rendered live in the browser on WebGPU: weather from climate records, soil water and snowpack, physically based sky and clouds, and trees and grass that grow, compete for light, change with the seasons and break in storms.</p>
    </td>
    <td width="50%" valign="top">
      <p>
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/icons/botany-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="assets/icons/botany-light.svg" />
          <img alt="" src="assets/icons/botany-light.svg" width="38" height="38" />
        </picture>
      </p>
      <p><strong>Botanical data and plant growth</strong></p>
      <p>Real species built from herbarium sheets, field photos and measured botanical data. We keep measurements separate from estimates, keep licences and credits attached to every file, and grow each species into portable 3D plant geometry.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p>
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/icons/applications-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="assets/icons/applications-light.svg" />
          <img alt="" src="assets/icons/applications-light.svg" width="38" height="38" />
        </picture>
      </p>
      <p><strong>Apps built on real sites</strong></p>
      <p>Tools that use the simulation and species library: exploring real species and the specimens behind them, planning a landscape to see decades of growth before anything is planted, and checking solar or wind sites where growing trees change the shade over time.</p>
    </td>
    <td width="50%" valign="top">
      <p>
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/icons/ai-workflow-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="assets/icons/ai-workflow-light.svg" />
          <img alt="" src="assets/icons/ai-workflow-light.svg" width="38" height="38" />
        </picture>
      </p>
      <p><strong>Tools for working with AI</strong></p>
      <p>The internal systems a small team needs to work with many agents across machines: keeping track of source licences and credits, running automated checks, coordinating work across repos, and training our own models on repeated human decisions.</p>
    </td>
  </tr>
</table>

## How the pieces fit together

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/architecture-light.svg" />
    <img alt="Diagram showing how specimens and traits feed species and 3D plant growth, which serves both standalone species exploration and real-time WebGPU site simulation alongside place and climate data, driving real-site apps and checked against real photographs." src="assets/architecture-light.svg" width="100%" />
  </picture>
</p>

Source files carry their licence and credit from intake. Plant geometry grows from species data on its own, so an app can use it with or without the full site simulator. Rendered scenes are compared against real photographs of the same places and conditions.

## What we're aiming for

We want to build the most realistic real-time simulation of the natural world that runs in any browser: real places, at real dates and times, growing as they actually would. We want real places and real plants within reach of anyone doing research, teaching or design. And we want the simulation to carry better real-time software apps than the web has seen so far, starting with our own.

## How we work

<table>
  <tr>
    <td width="46" align="center" valign="middle">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/icons/quality-dark.svg" />
        <source media="(prefers-color-scheme: light)" srcset="assets/icons/quality-light.svg" />
        <img alt="" src="assets/icons/quality-light.svg" width="28" height="28" />
      </picture>
    </td>
    <td valign="top">
      <strong>Quality comes before speed.</strong> We would rather ship one thing that holds up than ten that almost do.
    </td>
  </tr>
  <tr>
    <td width="46" align="center" valign="middle">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/icons/reality-dark.svg" />
        <source media="(prefers-color-scheme: light)" srcset="assets/icons/reality-light.svg" />
        <img alt="" src="assets/icons/reality-light.svg" width="28" height="28" />
      </picture>
    </td>
    <td valign="top">
      <strong>Reality is the judge.</strong> When a render and a photograph disagree, the photograph wins, and we find out which part of the simulation is wrong instead of tuning until it looks right.
    </td>
  </tr>
  <tr>
    <td width="46" align="center" valign="middle">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/icons/open-dark.svg" />
        <source media="(prefers-color-scheme: light)" srcset="assets/icons/open-light.svg" />
        <img alt="" src="assets/icons/open-light.svg" width="28" height="28" />
      </picture>
    </td>
    <td valign="top">
      <strong>Show what is still wrong.</strong> We keep measured facts separate from estimates and missing data. When we show work in progress, we show it issues and all, and say what is still wrong next to it.
    </td>
  </tr>
  <tr>
    <td width="46" align="center" valign="middle">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/icons/models-dark.svg" />
        <source media="(prefers-color-scheme: light)" srcset="assets/icons/models-light.svg" />
        <img alt="" src="assets/icons/models-light.svg" width="28" height="28" />
      </picture>
    </td>
    <td valign="top">
      <strong>We use AI fully and openly.</strong> AI runs through every step of how we work, and we say so. Every mistake teaches us something, and we turn it into a better way of working rather than a one-off fix.
    </td>
  </tr>
  <tr>
    <td width="46" align="center" valign="middle">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/icons/credits-dark.svg" />
        <source media="(prefers-color-scheme: light)" srcset="assets/icons/credits-light.svg" />
        <img alt="" src="assets/icons/credits-light.svg" width="28" height="28" />
      </picture>
    </td>
    <td valign="top">
      <strong>Credit where it's due.</strong> Our work stands on photographers, botanists, herbaria and open-data projects. We check every licence, credit the people behind each source, and ask whenever a licence doesn't cover what we need.
    </td>
  </tr>
</table>

---

> **Status:** Everything is still private while we work on it. We haven't decided what to make public or when. A devlog about how we build it is on the way.
