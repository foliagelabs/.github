<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg" />
    <img alt="Foliage Labs: real environments, simulated from measured data and rendered live in the browser." src="assets/hero-light.svg" width="100%" />
  </picture>
</p>

Foliage Labs builds software for simulating real places and how their plants grow over decades, running live in a web browser.

Most digital nature is built to look plausible from a single camera angle. We start from the other end: weather and climate records, soil water, elevation, sun geometry, herbarium specimens, field photography, and measured botanical traits. When a simulated scene disagrees with a photograph of the real place, the photograph wins, and we fix the underlying model instead of tweaking the render to hide the gap.

## What we work on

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
      <p><strong>Nature simulation and WebGPU rendering</strong></p>
      <p>Simulating real sites at real dates and times: station-adjusted climate and daily weather, two-layer soil water and snowpack, spectral sky and volumetric clouds, and stands of trees and grasses that grow, compete for light, follow local seasons, and respond to wind.</p>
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
      <p>Turning herbarium sheets, bark and field photos, and measured allometry into versioned species records and portable 3D plant geometry. Measured traits, estimates, and missing data stay separate, and every source file carries its licence, credit, and lineage from intake.</p>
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
      <p>Browser tools built on the simulation and species data: exploring real species alongside the specimens behind a 3D model, testing how a landscape planting matures over 5, 15, or 30 years, and studying how growing canopies change sun and shade on solar or wind sites.</p>
    </td>
    <td width="50%" valign="top">
      <p>
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/icons/ai-workflow-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="assets/icons/ai-workflow-light.svg" />
          <img alt="" src="assets/icons/ai-workflow-light.svg" width="38" height="38" />
        </picture>
      </p>
      <p><strong>AI-assisted engineering and review</strong></p>
      <p>Agents handle much of our engineering, research, and data processing across machines, supported by internal coordination and verification tools. For review work that repeats thousands of times, like screening reference photos or checking leaf cutouts, we train small models on our own decisions and use them only once they match our review on held-out tests.</p>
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

Plant geometry is generated from species data independently of any renderer, so an application can inspect individual plants without running a full site simulation.

## How we work

<table>
  <tr>
    <td width="46" align="center" valign="middle">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/icons/reality-dark.svg" />
        <source media="(prefers-color-scheme: light)" srcset="assets/icons/reality-light.svg" />
        <img alt="" src="assets/icons/reality-light.svg" width="28" height="28" />
      </picture>
    </td>
    <td valign="top">
      <strong>Simulation before appearance.</strong> When a render looks wrong next to a photograph, we trace the cause back to weather, soil, light, or growth parameters instead of patching a shader to make one frame look good.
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
      <strong>Measured facts separate from estimates.</strong> Species records distinguish direct measurements, cited proxies, and missing data. When we share work in progress, we note what is still wrong or unverified alongside it.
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
      <strong>Provenance and licences at intake.</strong> Our work depends on photographers, botanists, herbaria, and open datasets. Every file is tracked with its licence, credit, and allowed uses, and we ask before using material outside its terms.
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
      <strong>Failures become checks.</strong> We use AI openly across the stack. When a mistake slips past review, we turn it into an automated check, rule, or test so the same failure does not repeat.
    </td>
  </tr>
</table>

---

> **Status:** Everything is currently in private development. We have not yet decided what to publish or when; a devlog will follow once more of the work is ready to share.
