# Credits

Every model, text source and dataset in this repository is listed here with its authors, licence and link. An entry is added when the first file from that source is committed.

## 3D models

| Source                                                                                                | Authors                                                                                         | Licence                                                             | Use                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| [Z-Anatomy, Models of human anatomy](https://github.com/Z-Anatomy/Models-of-human-anatomy)            | Gauthier Kervyn (design, 3D, anatomy), Marcin Zielinski (Blender add-on) and the Z-Anatomy team | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)     | Every file in `models/` and the names and groups in `structures.json`                         |
| [BodyParts3D](https://dbarchive.biosciencedbc.jp/en/bodyparts3d/download.html)                        | The Database Center for Life Science (DBCLS), Japan; original model by Kousaku Okubo            | [CC BY-SA 2.1 Japan](https://creativecommons.org/licenses/by-sa/2.1/jp/deed.en) | Base geometry of the Z-Anatomy models                                                         |
| Cranial Nerves and Foramina                                                                           | University of Dundee, Centre for Anatomy and Human Identification (CAHID)                       | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)           | Listed by Z-Anatomy as a model used as reference or included and adapted (cranial nerves)     |

Source file: `Z-Anatomy.zip` (`Startup.blend`) from the Z-Anatomy repository, commit `bb293be456` (7 June 2024).

### Changes made to the models

- Exported to glTF binary (`.glb`), one file per body system, with modifiers applied and the original object names kept.
- Materials removed; the app colours parts itself.
- Curve resolution of vessels and nerves lowered; duplicate faces removed.
- Meshes simplified and compressed with meshoptimizer into a desktop and a lighter phone version.

### Areas left out

Z-Anatomy lists some sources whose licence is non-commercial or not stated, which is not compatible with CC BY-SA 4.0. The file does not mark which objects come from them, so the areas that may come from them are not included:

| Area                                                           | Listed source it may come from                                         | Licence of that source  |
| -------------------------------------------------------------- | ---------------------------------------------------------------------- | ----------------------- |
| Inner ear (cochlea, vestibule) and auditory ossicles           | Anatomy of the Inner Ear, University of Dundee School of Medicine      | CC BY-NC-SA 4.0         |
| Inside of the kidney (renal pelvis, intrarenal vessels)        | Kidney, Lissie Cowley                                                  | CC BY-NC 4.0            |
| Cortical gyri and sulci of the brain                           | Brainder                                                               | Not stated              |
| White matter of the brain and the spinal cord                  | White matter, University of Washington                                 | Not stated              |

The exact list of 178 left-out objects is kept in `pipeline/blender/leave_out.json` in the [AnatomyOverview](https://github.com/durgadas-karmakar07/AnatomyOverview) repository. These areas may be added later from a source with a compatible licence.

## Text

None yet.

## Structured data

`structures.json` is generated from the Z-Anatomy object names and group labels (see above). Body regions come from the "Main divisions" collections of the same file. The `kind` of each part is a first guess from its name and system and will be checked against sourced data.
