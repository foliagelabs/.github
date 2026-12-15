<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg" />
    <img alt="Foliage Labs — Simulating real places and how their plants grow over decades, grounded in real specimens, checked against photographs, built with AI." src="assets/hero-light.svg" width="100%" />
  </picture>
</p>

A small team that builds with AI at every step. We simulate real places and how their plants grow over decades. Our renderer has to match photographs of those places, not just look plausible. And we're building a library of real species from real specimens: leaves cut from herbarium sheets, bark from field photos, and measured traits from botanical data.

We can take this on as a small team because AI runs through every step of how we work — well beyond writing code. Agents handle much of the engineering, research, and data processing. Some jobs require the same judgement thousands of times, like choosing reference photographs or checking each leaf cut from a herbarium sheet. For those, we train our own models on our own decisions, and a model takes over only once it does the job as well as we do. Every failure becomes a rule or a check, so we can move fast without cutting corners.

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
      <p>Real places, at real dates and times, simulated over decades and rendered in real time in the browser on WebGPU — climate and station-grounded weather, soil moisture and snowpack, spectral sky and volumetric clouds, and trees and grasses that grow, compete for light, and change with the seasons.</p>
    </td>
    <td width="50%" valign="top">
      <p>
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/icons/botany-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="assets/icons/botany-light.svg" />
          <img alt="" src="assets/icons/botany-light.svg" width="38" height="38" />
        </picture>
      </p>
      <p><strong>Botanical evidence &amp; plant generation</strong></p>
      <p>A structured collection of real plant species assembled from herbarium specimens, field photography, and measured botanical data. Measurements, estimates, licences, and source credits stay attached all the way from intake to species-calibrated procedural 3D plant geometry.</p>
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
      <p><strong>Applications on real sites</strong></p>
      <p>Practical web software built on the simulation and species library: interactive plant and specimen exploration for research and teaching, landscape design showing decades of growth before anything is planted, and site analysis for uses like solar and wind siting where growing canopies reshape shade over time.</p>
    </td>
    <td width="50%" valign="top">
      <p>
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/icons/ai-workflow-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="assets/icons/ai-workflow-light.svg" />
          <img alt="" src="assets/icons/ai-workflow-light.svg" width="38" height="38" />
        </picture>
      </p>
      <p><strong>AI-native engineering &amp; tooling</strong></p>
      <p>Supporting systems built for a small human team working alongside many AI agents across machines: content-addressed asset provenance and rights checks, automated verification gates, multi-agent coordination, and custom judgement models trained on our own review decisions.</p>
    </td>
  </tr>
</table>

## How the pieces fit together

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/architecture-light.svg" />
    <img alt="System flow: Real-World Evidence flows to Botany and Plant Growth, then to World Simulation on WebGPU, and on to Domain Applications, with a photograph verification loop back to the simulation and a shared foundation of Provenance and Licensing, AI-Native Engineering, and Human-Judged Models." src="assets/architecture-light.svg" width="100%" />
  </picture>
</p>

Each layer has a clear boundary: source material carries its licence and attribution from intake, plant geometry is generated from calibrated botanical records independently of any single renderer, and rendered sites are checked continuously against real photographs of the same places and conditions.

## What we're aiming for

We want to build the most realistic real-time simulation of the natural world that runs in any browser: real places, at real dates and times, growing as they actually would. We want real places and real plants within reach of anyone doing research, teaching, or design — where a designer can test how a planting matures over decades, a researcher can trace which traits were measured versus estimated, and a browser can run software grounded in physical reality rather than approximation.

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
      <strong>Reality is the judge.</strong> When a render and a photograph disagree, the photograph wins — we find out which part of the simulation is wrong instead of tuning until it looks right.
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
      <strong>Honest about work in progress.</strong> We keep measured facts separate from estimates and missing data, and when we share work, we show it issues and all — saying what is still wrong right next to it.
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
      <strong>AI, fully and openly.</strong> We use AI across engineering, research, and curation, and we say so. Every mistake teaches us something, and we turn it into a better rule, check, or workflow rather than a one-off fix.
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
      <strong>Credit where it's due.</strong> Our work stands on photographers, botanists, herbaria, and open-data projects. We check every licence, credit the people behind each source, and ask whenever a licence doesn't cover what we need.
    </td>
  </tr>
</table>

---

> **Current status:** Everything is currently in active private development. More — including a devlog about how we build — will follow as the work matures.
