# Changelog

## 0.7.0

A part's features become objects a run can learn, an assembly is one object, and
the decision-maker is gone.

### Added

- **A memory whose objects are the features.** `MontyCad.Training.write_library/3`
  takes `labels: :features` and writes one object per feature record of the part
  — `<part>/<feature>` — with the stock no feature claims as `<part>/body`, so a
  compositional run learns a bore rather than the lump a bore is cut into. The
  body and the faces the recognition could not explain are one object: the file is
  keyed by object id, and two records under one id are one object to a run.
- **A part's features as labels.** `MontyCad.Scene.new/2` takes a
  `Quiddity.Recognition`, and the scene's mask then carries one id per feature
  record instead of one id for the whole part; the faces no feature claims carry
  the body's id, and `:target` — or, unset, the feature the start pose looks at —
  is the object a supervised episode scores against. A face the recognition could
  not explain carries the body's id, never a feature's.
- **An assembly is one object.** `MontyCad.Assembly.place/3` moves a part's
  nodes — locations and every pose direction — into an assembly frame from
  quiddity's 3×4 placement, `Assembly.meshes/2` merges its instances into one
  mesh, and `Training.write_assembly/4` writes one object whose nodes came from
  several files.
- **The part as a mesh for the physics world.** `MontyCad.Export.part_mesh/2`
  and `MontyCad.Export.feature_meshes/2` give the whole tessellation, or one mesh
  per feature record plus the body, in metres, as plain vertices and triangles.
- **A memory taught through the run's own lens.** `Training.nodes/2` takes
  `:fov_x` (66° by default), so a feature memory is sampled through the field of
  view the run's patch camera makes rather than a fixed, wider one.
- **A CAD program's own part as the fixture** — a SolidCraft plate with three
  through bores, recognised face by face.

### Changed

- `Scene.open/2` takes `:labelled` to read the recognition; a part that cannot
  be recognised is an error, not an unlabelled scene.
- A defined pose is written as `1.0`/`0.0`, as Monty's own libraries hold it, and
  the exported neutral grey is equal in its three channels.

### Fixed

- `Training` skips a visit whose surface fit failed, as Monty's sensor never
  hands such a patch to a module; the plate's memory keeps nodes that can earn
  evidence.

### Removed

- **`MontyCad.Policy.FeatureWalk`** — a motor policy that steered by the exact
  geometry. It decided, at every step, what the experiment was meant to measure,
  and under it the sensor barely moved: the patch stopped being a new observation.
  The package's job is the part-to-memory join, not a decision-maker.
- **`MontyCad.Gen`, `MontyCad.Gen.Policy`, `MontyCad.Gen.Transform`,
  `monty_cad.gen.policy`, `monty_cad.gen.transform`** — generators for plugin
  modules. A memory needs no plugin, so the scaffolding went with the policy.
- **`MontyCad.Plugin.Check` and `mix monty_cad.plugin.check`** — the check existed
  to validate the descriptions of the plugins above.
- **The `ex_monty_plugin` dependency**, which only those modules used.

## 0.6.2

The front page is a map, and the release notes moved off it.

### Changed

- `README.md` had a paragraph about where the documentation is generated from as
  its second paragraph — a fact about this repository, not about the package. It
  is now part of a table of where each other question is answered: the modules in
  the order a reader meets them, the bridge, the check, and the development page.
- "Releasing" moved to `docs/development.md`, with the layout, the one rule this
  package keeps (where the framework has an answer, the framework's answer is
  called), the tests, and CI.
- The API reference groups the modules a reader came for — `The join`,
  `A policy with the part`, `Writing a plugin` (with its three mix tasks), and
  `Where the files come from` — instead of `The join` and a loose list.

## 0.6.1

The percept a run can load, and a memory sampled per part.

### Fixed

- **Pose vectors are nine flat numbers.** Monty's export writes them that way; a
  percept that wrote them shaped made a run crash in burst sampling on a CAD
  memory.

### Added

- **`Training.write_library/3` and `Training.spacing/1`** — a memory of parts is
  sampled per part, so a library of parts is not a library of densities.

## 0.6.0

### Changed

- **`Policy.FeatureWalk`'s `visited` is a list of feature ids, not a `MapSet`.**
  The walk is a policy's value and it is handed to whoever keeps it; a `MapSet`
  in it made an empty walk a term no caller outside this package could pass to a
  function typed against the walk's own contract (`mix dialyzer`'s
  `call_without_opaque`). `state_dict/1` answers the same map it did.

## 0.5.0

- **`Policy.FeatureWalk`** — the walk from feature to feature over a part:
  keep the standoff, then take one step towards the feature the recognition
  names, then the next.
- **`Inputs`** — a part is a name in `$MONTY_DATA/parts` (the `.step`/`.stp`
  extension optional), and a memory's address is
  `$MONTY_LIBRARIES/<release>/<name>.jsonl.gz`.
- **`Percept`'s `:units`** — millimetres by default, which is what a part is
  measured in, and metres for a library a run loads.
- **`Library.records/1`** writes every feature column as a list, which is the
  shape the framework's graph memory reads.

## 0.4.0

- **`Scene`** — a part as the scene a world steps: what a sensor sees, the pose
  to start one in, the primary target, and the semantic ids as labels.

## 0.3.0

### Changed — breaking

- **The plugin contract is `MontyPlugin`, from `ex_monty_plugin`.**
  `MontyCad.Plugin` is gone: a description is one map, and two definitions of what
  belongs in it are two answers to one question — one asked of a policy written
  here and one asked of a policy written somewhere else. A module that said
  `@behaviour MontyCad.Plugin` now says `@behaviour MontyPlugin` (add the package
  as a dependency), and `MontyCad.Plugin.conforms?/1` is
  `MontyPlugin.conforms?/1`. `mix monty_cad.gen.policy` emits the new name, so a
  freshly generated plugin needs no edit.
- **`MontyCad.Plugin.Check` with it** — `problems/1` and `plugins/1` read the
  shared contract, so a plugin of another package is checked the same way. The
  callbacks a kind requires stay here: that is knowledge of the framework's behaviours, not
  of the contract.

### Added

- **`MontyCad.Plugin.Check`** and **`mix monty_cad.plugin.check`** — every module of
  an application that describes itself as a plugin, checked against the contract:
  the description conforms, and the callbacks its kind requires are exported. The
  compiler already refuses a missing callback; a description is a map, and a map
  drifts silently.

## 0.2.0

Code generators, and the contract they generate against.

### Added

- **`MontyCad.Plugin`** — what a plugin tells a cluster about itself
  (`name`, `kind`, `version`, `placement`, `needs`), and `conforms?/1`, which says
  what is wrong with a description rather than only that something is.
- **`mix monty_cad.gen.policy NAME`** — a motor policy: the callbacks
  `Monty.Frameworks.Models.MotorPolicies.MotorPolicy` requires, the `describe/0` a
  cluster asks for, and a test that holds both. `call/6` raises until the decision
  is written.
- **`mix monty_cad.gen.transform NAME`** — a sensor transform: the one callback
  `Monty.SensorModules.SensorModule.Transform` requires, and a test that asserts
  the module is a transform.
- **`MontyCad.Gen`** — the shared half: plugin names, the host application's
  namespace, and formatted output, so a generated file is never the first thing a
  formatter has to touch.

## 0.1.0

The first release: an Elixir Monty Studio graph memory built from a STEP part.

### Added

- **The percept.** `MontyCad.Percept` turns a `Quiddity.Frame` into the
  observation the framework's sensor modules read (`semantic_3d`, shaded `rgba`,
  `cam_to_world`) and calls the framework's own `ObservationProcessor` for the message:
  pose vectors, whether the pose is defined, principal curvatures, `on_object`,
  `object_coverage`.
- **Training from CAD.** `MontyCad.Training` samples the part's surface at a
  chosen spacing, takes a percept at each visit and answers the visits, with the
  face and the feature family quiddity's recognition gives for each.
- **The library.** `MontyCad.Library` writes the graph memory a run loads —
  gzipped JSON lines, one record per node — and `MontyCad.Training.write/4` does
  all three steps in one call.
- **A task.** `mix monty_cad.train` is the same job from a shell, and prints the
  nodes, the features held and the nodes per feature family.
