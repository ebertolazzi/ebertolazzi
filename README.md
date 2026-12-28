<div align="center">

# Enrico Bertolazzi

**Associate Professor of Numerical Analysis** · Department of Industrial Engineering, University of Trento

<p>
  <a href="https://e.bertolazzi.dii.unitn.it/">
    <img alt="Homepage" src="https://img.shields.io/badge/Homepage-e.bertolazzi.dii.unitn.it-0A66C2?style=flat-square&logo=googlechrome&logoColor=white">
  </a>
  <a href="https://bery2001.codeberg.page">
    <img alt="Teaching" src="https://img.shields.io/badge/Teaching-lecture%20notes-2185D0?style=flat-square&logo=bookstack&logoColor=white">
  </a>
  <a href="mailto:enrico.bertolazzi@unitn.it">
    <img alt="Email" src="https://img.shields.io/badge/Email-enrico.bertolazzi%40unitn.it-D14836?style=flat-square&logo=maildotru&logoColor=white">
  </a>
  <a href="https://orcid.org/0000-0000-0000-0000">
    <img alt="ORCID" src="https://img.shields.io/badge/ORCID-profile-A6CE39?style=flat-square&logo=orcid&logoColor=white">
  </a>
  <a href="https://scholar.google.com/citations?user=XXXXXXXX">
    <img alt="Google Scholar" src="https://img.shields.io/badge/Scholar-profile-4285F4?style=flat-square&logo=googlescholar&logoColor=white">
  </a>
  <img alt="Profile views" src="https://komarev.com/ghpvc/?username=ebertolazzi&style=flat-square&color=blue&label=profile+views">
</p>

</div>

---

### About

Numerical analyst at the University of Trento.

The code here is the software side of that work: **C++ libraries**,
many with **MATLAB bindings**, built to be embedded in simulation
and control toolchains rather than run once for a paper.

---

### Toolchain

<p>
  <img alt="C++"    src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white">
  <img alt="MATLAB" src="https://img.shields.io/badge/MATLAB-E16737?style=for-the-badge">
  <img alt="Maple"  src="https://img.shields.io/badge/Maple-A61C00?style=for-the-badge">
  <img alt="Rust"   src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="CMake"  src="https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white">
  <img alt="Rake"   src="https://img.shields.io/badge/Rake-CC342D?style=for-the-badge&logo=ruby&logoColor=white">
  <img alt="LaTeX"  src="https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white">
</p>

---

### Flagship libraries

| Project | Description | Documentation | Stars |
|---|---|:---:|:---:|
| **[Clothoids](https://github.com/ebertolazzi/Clothoids)** | C++/MATLAB library for clothoid curves: $G^1$ and $G^2$ fitting, offsetting, intersection, clothoid splines. Used for path planning and road geometry. | [![docs](https://img.shields.io/badge/docs-online-007EC6?style=flat-square&logo=readthedocs&logoColor=white)](https://ebertolazzi.github.io/Clothoids/) | ![stars](https://img.shields.io/github/stars/ebertolazzi/Clothoids?style=flat-square&label=%E2%AD%90&color=f1c40f) |
| **[Splines](https://github.com/ebertolazzi/Splines)** | Interpolating splines in one and two dimensions: cubic, Akima, Bessel, PCHIP, quintic, bilinear, bicubic and biquintic, with MATLAB interface. | [![docs](https://img.shields.io/badge/docs-online-007EC6?style=flat-square&logo=readthedocs&logoColor=white)](https://ebertolazzi.github.io/Splines/) | ![stars](https://img.shields.io/github/stars/ebertolazzi/Splines?style=flat-square&label=%E2%AD%90&color=f1c40f) |
| **[UtilsLite](https://github.com/ebertolazzi/UtilsLite)** | Shared foundation layer: threading, console utilities, tables, timing and numerical helpers. | [![docs](https://img.shields.io/badge/docs-online-007EC6?style=flat-square&logo=readthedocs&logoColor=white)](https://ebertolazzi.github.io/UtilsLite/) | ![stars](https://img.shields.io/github/stars/ebertolazzi/UtilsLite?style=flat-square&label=%E2%AD%90&color=f1c40f) |
| **[GenericContainer](https://github.com/ebertolazzi/GenericContainer)** | Dynamically typed C++ container for exchanging heterogeneous data across MATLAB, Lua and C++ boundaries. | [![docs](https://img.shields.io/badge/docs-online-007EC6?style=flat-square&logo=readthedocs&logoColor=white)](https://ebertolazzi.github.io/GenericContainer/) | ![stars](https://img.shields.io/github/stars/ebertolazzi/GenericContainer?style=flat-square&label=%E2%AD%90&color=f1c40f) |
| **[Astro](https://github.com/ebertolazzi/Astro)** | Orbital mechanics and trajectory routines developed for the Global Trajectory Optimisation Competition (GTOC). | [![docs](https://img.shields.io/badge/docs-online-007EC6?style=flat-square&logo=readthedocs&logoColor=white)](https://ebertolazzi.github.io/Astro/) | ![stars](https://img.shields.io/github/stars/ebertolazzi/Astro?style=flat-square&label=%E2%AD%90&color=f1c40f) |
| **[quarticRootsFlocke](https://github.com/ebertolazzi/quarticRootsFlocke)** | Accurate and robust computation of cubic and quartic polynomial roots — a C++ rewrite of Flocke's `rpoly.f`. | [![docs](https://img.shields.io/badge/docs-online-007EC6?style=flat-square&logo=readthedocs&logoColor=white)](https://ebertolazzi.github.io/quarticRootsFlocke/) | ![stars](https://img.shields.io/github/stars/ebertolazzi/quarticRootsFlocke?style=flat-square&label=%E2%AD%90&color=f1c40f) |

---

### Research

- **Optimal control** — indirect methods, boundary value problems,
  symbolic generation of first-order necessary conditions.
- **Nonlinear programming** — interior-point methods,
  differential-algebraic constraints.
- **Geometry for motion planning** — clothoid curves,
  $G^1$/$G^2$ interpolation, road and trajectory reconstruction.
- **Approximation theory** — spline interpolation,
  shape-preserving schemes.
- **Numerical linear algebra** — structured (BABD) solvers,
  BLAS/LAPACK abstraction layers.

**Publications:**
[ORCID](https://orcid.org/0000-0000-0000-0000) ·
[Google Scholar](https://scholar.google.com/citations?user=XXXXXXXX) ·
[Academic homepage](https://e.bertolazzi.dii.unitn.it/)

---

### Teaching

Lecture notes, exercises and summaries, freely available under
the **CC BY-NC-SA 4.0** licence.

[![Lecture notes](https://img.shields.io/badge/Lecture_notes-bery2001.codeberg.page-2185D0?style=for-the-badge&logo=codeberg&logoColor=white)](https://bery2001.codeberg.page)

---

### GitHub at a glance

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=ebertolazzi&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&theme=tokyonight">
  <img height="170" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=ebertolazzi&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&theme=default">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=ebertolazzi&layout=compact&langs_count=8&hide_border=true&theme=tokyonight">
  <img height="170" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ebertolazzi&layout=compact&langs_count=8&hide_border=true&theme=default">
</picture>

<br><br>

<!-- Contribution snake: generated by .github/workflows/snake.yml and served from
     this same repository, so it does not depend on any third-party service.
     Uncomment once the workflow has run at least once. -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ebertolazzi/ebertolazzi/output/github-snake-dark.svg">
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/ebertolazzi/ebertolazzi/output/github-snake.svg">
</picture>

</div>

---

<div align="center">
<sub>Most of this code ships inside other people's simulations. If it helped, a ⭐ is welcome.</sub>
</div>

