# Changelog

All notable changes to `robot-description` will be documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `README.md` / `README_zh-CN.md`: DACH gripper models paragraph and
  `docs/images/DACH_TRON2B_grippers.jpg` comparing the fixed, articulated and
  wrist-camera `DACH_TRON2B` grippers.
- `DACH_TRON2B`: `robot_grasper_wristcam` URDF / MJCF (short gripper with dual
  wrist cameras) and the two `wrist_roll_*_Link_cam.STL` bracket meshes,
  synced from develop.

### Fixed
- `SFYG` / `WFYG` (TRON2A and TRON2B): restore the `arm6_Link` inertia fix
  from #3. The 1.4.0 entry says it was applied everywhere, but the model
  sync in 29217cb wrote the old ~1.5e-3 kg·m² value back into 12 files:
  the TRON2A `robot.urdf` and xacro, and the TRON2B `robot.urdf`,
  `robot_rl.urdf`, xacro and MJCF. All URDF, xacro and MJCF files now carry
  (7.6e-7, 7.6e-7, 1.4e-6) kg·m² again. The USD physics layers still need
  to be re-exported with the corrected value.

## [1.4.0] — 2026-12-03

### Added
- `README.md` / `README_zh-CN.md`: the Hugging Face badge now points to the
  `limxdynamics/tron2-robot-description` mirror, and a new badge opens the
  TRON2 Teleop browser demo on Hugging Face Spaces.
- `THIRD_PARTY_NOTICES.md`: record where the AgileX meshes come from, with
  upstream commits and license texts: the YG Piper X arm and gripper fingers
  from `piper_ros` (MIT, §2.1) and the DAM Ranger Air chassis from
  `ugv_gazebo_sim` (BSD, §2.2). The YG `gripper_base_Link` is AgileX's
  100 mm gripper base (`piper_description/meshes/gripper_base_100_v2.dae`),
  also covered by the `piper_ros` MIT notice.
  The Piper row no longer lists `DA` / `DACH`, whose arms do not use Piper
  meshes.
- `README.md` / `README_zh-CN.md`: document the `DAM` variant (variants table
  with render, sensors, model mass, variant details); `docs/images/render_DAM_TRON2A.jpg`.
- `DAM_TRON2A` / `DAM_TRON2B`: new variants, a `DACH` upper body on a
  lift stand and an AgileX Ranger Air mobile chassis (URDF, xacro, MJCF,
  USD, meshes); listed in `ASSETS.md` and `THIRD_PARTY_NOTICES.md`.
- `DACH_TRON2A`: `xml/robot_vis.xml` (convex decomposition) and its wrist
  collision meshes for reference-motion collision checks.
- `README.md` / `README_zh-CN.md`: "Model mass" section listing the
  simulation model mass of every TRON2A / TRON2B variant, with a
  reproduce command and a note that these are not hardware specs
  (#2).
- `docs/images/render_*.jpg`: uniform MuJoCo renders of all eight TRON2A
  variants, the SF zero vs knees-forward comparison, and a README banner
  (see `ASSETS.md` §3.7).
- `README.md` / `README_zh-CN.md`: banner, badges, Quick start and a
  Variants table with a render per variant (merging the former Variant
  overview); Models sections now use the table instead
  of per-section images.
- Open-source scaffolding: `NOTICE`, `THIRD_PARTY_NOTICES.md`,
  `SECURITY.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `ASSETS.md`.
- GitHub CI workflow: URDF `check_urdf`, MuJoCo XML load smoke test,
  xacro expansion, XML lint, license / TODO scan.
- Issue templates and PR template under `.github/`.
- `README.md`: "Scope" (included vs. explicitly excluded), "Verification"
  (CI-equivalent local commands), "Cite & support" sections; SPDX header.
- `package.xml`: `<url>` (website / repository / bugtracker) and
  `<author>` metadata.

### Changed
- `DA_TRON2B` / `DACH_TRON2B` / `DASF_TRON2B` / `DASF2_TRON2B` /
  `DAM_TRON2B`: gripper link and jaw (fingertip) meshes replaced with the
  new, lighter models; the USD `robot_base.usd` of each variant is
  regenerated to match.
- `<version>` bumped from `0.0.0` to `0.1.0` for first public release.
- `package.xml`: enriched `<description>`, `<maintainer>`, and `<author>`
  metadata; ROS package name kept as `robot_description` for backwards
  compatibility with existing downstream `<depend>` declarations. Rename
  to `tron2_robot_description` is tracked as a future breaking change
  and intentionally deferred.
- `.gitignore`: added ROS build dirs, editor junk, CAD source formats,
  and an explicit deny-list for run-time artifacts that must not be
  committed here (`*.onnx`, `*.pt`, `*.so`, `*.dll`, `*.whl`, `*.bag`,
  `*.mcap`, …).
- `README.md` / `README_zh-CN.md`: consolidated duplicated content
  without dropping information. The knees-forward / 180° hip-yaw
  explanation now lives only in "Joint zero convention"; "Scope" and
  "Repository layout" are merged; the per-variant "Models" subsections
  became a compact "Variant details" table (IMU details moved to the
  sensors table); "License & attribution" moved to the end, text
  unchanged. About 336 → 240 lines per language.
- Repository links in the READMEs, `package.xml`, `CONTRIBUTING.md`,
  `THIRD_PARTY_NOTICES.md` and the citation now point to
  `github.com/limxdynamics/tron2-robot-description` instead of the
  former `limx-tron2` organization.

### Removed
- README "Distribution" note, which disclosed a private internal Git
  server address.
- Discussions links (README and `.github/ISSUE_TEMPLATE/config.yml`):
  Discussions are not enabled on this repository; questions go to
  Issues.

### Fixed
- `DACH_TRON2B`: `xml/robot_grasper.xml` adds collision geoms to the
  gripper crank and bar links and excludes the crank-bar and bar-jaw
  contact pairs, so a gripped object no longer slips out between the
  base and the fingertips.
- README "Model mass": `DA` / `DACH` totals include the fixed stand
  (`base_2_Link` column, 10 kg, and `base_3_Link` base plate, 20 kg),
  which made the dual-arm robot read as about 60 kg. A footnote now says
  so and gives the robot mass without the stand; the roll cage of the
  legged variants is listed among the parts not modeled.
- README "Joint zero convention": the calibration note stated that
  every robot's factory zero matches the URDF zero, which contradicted
  the TRON2B convention in the same section. It now applies to TRON2A
  only.
- `SFYG` / `WFYG` (TRON2A and TRON2B): `arm6_Link` inertia corrected to
  principal moments (7.6e-7, 7.6e-7, 1.4e-6) kg·m², matching its
  38 × 38 × 12 mm mesh and 7 g mass. The previous value (~1.5e-3 kg·m²)
  was geometrically impossible for this part and was present in the
  TRON2A `robot.urdf` / xacro and in every TRON2B format (MJCF, URDF,
  `robot_rl.urdf`, USD physics layer); all formats now agree (#3).
- CI license / provenance marker scan no longer fails on reviewed,
  legitimate uses of flagged words (e.g. the Isaac Sim EULA row in
  `THIRD_PARTY_NOTICES.md`); such lines are listed verbatim in
  `.github/ci-scan-allowlist.txt`, and any other or edited match still
  fails the job.

### Pending owner sign-off (blocks first public tag)
- Provenance and re-distribution terms for all STL / USD meshes
  (see `⚠ TO CONFIRM` rows in `THIRD_PARTY_NOTICES.md`).
- Publication decision for external hardware model names on YG variants
  (RoboSense Fairy96, AgileX Piper X, Huace M722, Jetson Orin NX,
  Intel RealSense D435).
- EXIF strip and content review of `docs/images/*.jpg`.
- Confirmation that the "factory-calibrated zero" description and the
  180° hip-yaw "knees-forward" note are cleared for public release.

## [1.3.0] — 2026-08-21

### Added
- `README.md` / `README_zh-CN.md`: new `DASF_TRON2A` and `DASF2_TRON2A`
  Models subsections, plus "Variant overview" and "External sensors by
  variant" table rows for both — `DASF_TRON2A` is a top-bottom combined
  humanoid (`SF` legs + `DACH` dual-arm/head upper body); `DASF2_TRON2A`
  is a centaur-style variant (two `SF`-style leg pairs, front/back, plus
  a `DACH` upper body).
- `ASSETS.md`: documented the TRON2B robot family (8 variants — `DA`,
  `DACH`, `WF`, `SF`, `WFYG`, `SFYG`, `DASF`, `DASF2_TRON2B`) as
  ✅ Confirmed for public release, based on a full (non-sampled) header /
  metadata scan across all 251 STL and 40 USD files (zero hits for
  leaked paths, usernames, CAD filenames, serials, or authoring
  metadata). **Not yet pushed** — two TRON2B USD files
  (`DASF_TRON2B`/`DASF2_TRON2B` `robot_base.usd`, ~111–113 MiB) exceed
  GitHub's 100 MiB hard limit and require Git LFS or re-export before
  an actual TRON2B push.

### Changed
- `docs/images/DASF.jpg`, `DASF2.jpg`, `WFYG.jpg`, `SFYG_0.jpg`: replaced
  with manually-captured hardware screenshots (previously
  pybullet-rendered placeholders).
- README (EN/中文): rewrote the "Joint zero convention" section to
  explicitly distinguish `tron2a/` (URDF zero = real robot's
  factory-calibrated zero; knees-forward needs a 180° hip-yaw software
  offset) from `tron2b/` (URDF zero is defined directly as the
  knees-forward pose, intentionally not matching factory zero, for
  training / visualization convenience — requires an inverse offset at
  deployment).
- README (EN/中文): simplified the `SFYG_TRON2A` section to a single
  overview image with a pointer to "Joint zero convention", removed the
  "(for ATEC)" qualifier from the `WFYG_TRON2A` / `SFYG_TRON2A` headers.
- Fixed stale `tron2/` path references (left over from the
  `tron2` → `tron2a` rename) in `README.md`, `README_zh-CN.md`,
  `.github/workflows/ci.yml`, and `.github/CODEOWNERS`.

### Removed
- `docs/images/SFYG_1.jpg` (superseded by the single-image `SFYG_0.jpg`
  overview).

## [0.1.0] — TBD

First public release. Contents:

- 6 robot variants under `tron2/`:
  `DA_TRON2A`, `DACH_TRON2A`, `WF_TRON2A`, `SF_TRON2A`,
  `WFYG_TRON2A`, `SFYG_TRON2A`.
- Each variant ships URDF, xacro, MuJoCo XML, STL meshes, and USD assets.
- ROS 1 (catkin) and ROS 2 (ament_cmake) install rules via
  `package.xml` and `CMakeLists.txt`.

[Unreleased]: https://github.com/limxdynamics/tron2-robot-description/compare/v1.4.0...HEAD
[1.4.0]: https://github.com/limxdynamics/tron2-robot-description/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/limxdynamics/tron2-robot-description/compare/v1.2.0...v1.3.0
[0.1.0]: https://github.com/limxdynamics/tron2-robot-description/releases/tag/v0.1.0
