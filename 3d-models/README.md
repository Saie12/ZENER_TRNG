# 3d-models/

Exported 3D geometry for ZENER_TRNG.

| File | Contents |
|---|---|
| `board-3d.obj.zip` | Official EasyEDA `get3DFile` export (OBJ) of the assembled board, components only |
| `manifest.json` | Export metadata, board UUID, file size, model coverage |

71 of 73 placed parts carry a real 3D model. `FID1`, `FID2` and `FID3`
(fiducials) are **unbound by design** — they are bare copper marks with no
physical body, so they correctly have no model.

Source: EasyEDA `pcb export-3d --format obj`. Generated 2026-12-05.
