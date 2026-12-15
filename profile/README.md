<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg" />
    <img alt="Foliage Labs: real environments, simulated from measured data and rendered live in the browser." src="assets/hero-light.svg" width="100%" />
  </picture>
</p>

Foliage Labs is an independent software organization simulating real places and how their plants grow over decades, live in a web browser. Despite the name, it is not a university group or a traditional research lab. Right now it is just one person building with AI across engineering, data, and graphics, and I am looking for people who want to help.

Most 3D nature is made to look good from one camera angle. I am trying to work from the other end: real weather and climate records, soil water, elevation, sun paths, herbarium sheets, field photos, and measured plant traits. When a render disagrees with a photograph of the real place, the photograph wins, and the goal is to fix the underlying simulation instead of tweaking the look to hide the gap.

## What I'm working on

<table>
  <tr>
    <td width="50%" valign="top">
      <p><picture><source media="(prefers-color-scheme: dark)" srcset="assets/icons/simulation-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/icons/simulation-light.svg" /><img alt="" src="assets/icons/simulation-light.svg" width="28" height="28" align="absmiddle" /></picture>&nbsp;&nbsp;<strong>Nature simulation and WebGPU rendering</strong></p>
      <p>Real sites at real dates and times: climate and station weather, soil water and snowpack, physically based sky and clouds, and trees and grasses that grow, compete for light, follow local seasons, and move in the wind.</p>
    </td>
    <td width="50%" valign="top">
      <p><picture><source media="(prefers-color-scheme: dark)" srcset="assets/icons/botany-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/icons/botany-light.svg" /><img alt="" src="assets/icons/botany-light.svg" width="28" height="28" align="absmiddle" /></picture>&nbsp;&nbsp;<strong>Botanical data and plant growth</strong></p>
      <p>Turning herbarium sheets, bark and field photos, and measured growth data into species records and portable 3D plant geometry. Measured traits, rough estimates, and missing data stay separate, and every source file keeps its licence and credit from the start.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><picture><source media="(prefers-color-scheme: dark)" srcset="assets/icons/applications-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/icons/applications-light.svg" /><img alt="" src="assets/icons/applications-light.svg" width="28" height="28" align="absmiddle" /></picture>&nbsp;&nbsp;<strong>Apps for real sites</strong></p>
      <p>Browser tools built on the simulation and species data: exploring real species alongside the specimens behind a 3D model, seeing how a landscape planting matures over 5, 15, or 30 years, and checking how growing trees change sun and shade on solar or wind sites.</p>
    </td>
    <td width="50%" valign="top">
      <p><picture><source media="(prefers-color-scheme: dark)" srcset="assets/icons/ai-workflow-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/icons/ai-workflow-light.svg" /><img alt="" src="assets/icons/ai-workflow-light.svg" width="28" height="28" align="absmiddle" /></picture>&nbsp;&nbsp;<strong>Tools and building with AI</strong></p>
      <p>Agents handle much of the coding, research, and data processing across machines, using custom tools for coordination, asset tracking, and automated checks. Some of these tools are built to stand on their own and will sometimes be released as open software. For repetitive review work like screening photos or leaf cutouts, I train small models on my own decisions and only use them once they match my review on fresh tests.</p>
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

Plant geometry is generated from species data on its own, so an app can inspect individual plants without running a full site simulation.

## Ground rules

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
      <strong>Simulation before appearance.</strong> When a render looks wrong next to a real photo, trace the cause back to weather, soil, light, or growth instead of patching a shader to make one frame look good.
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
      <strong>Keep measured facts separate from guesses.</strong> Species records keep real measurements, rough estimates, and missing data distinct. When work in progress is shared, what is still wrong or unfinished gets listed beside it.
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
      <strong>Credit and licences from the start.</strong> This work relies on photographers, botanists, herbaria, and open datasets. Every file is tracked with its licence, credit, and allowed uses, and nothing gets used outside its terms without asking first.
    </td>
  </tr>
  <tr>
    <td width="46" align="center" valign="middle">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/icons/tools-dark.svg" />
        <source media="(prefers-color-scheme: light)" srcset="assets/icons/tools-light.svg" />
        <img alt="" src="assets/icons/tools-light.svg" width="28" height="28" />
      </picture>
    </td>
    <td valign="top">
      <strong>Use existing tools first, build when nothing fits.</strong> I rely on open-source libraries, simulators, and public datasets wherever they do the job, and build new tools only when existing ones fall short on the actual problem. When a new tool turns out useful on its own, it may get released as open software.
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
      <strong>Turn mistakes into checks.</strong> AI is used openly everywhere here. When an error slips through, it becomes a test, rule, or automated check so it does not keep coming back.
    </td>
  </tr>
</table>

---

> **Status:** Everything is currently in private development. Some of the tools built along the way will likely be released as open software when they are ready, and a devlog about how things are built is on the way.
>
> **Looking for help:** There is plenty of interesting work across WebGPU graphics, simulation, botany and species data, web apps, and AI agent tooling. If any of this sounds like something you want to work on together, join the [Discord](https://discord.gg/esFkF5Ws9M) or reach out at [hello@foliagelabs.dev](mailto:hello@foliagelabs.dev).
