# Human Bones as NURBS STEP Solids

209 individual human bones as closed NURBS solids in STEP format, ready to open in CAD. Version 1.0.0.

![Bones in place](preview/skeleton.png)

## Why this is useful

Bone models are usually shared as triangle meshes with thousands of facets. Here each bone is a solid made of a few smooth faces: the median is 4 faces, and 183 of the 209 bones have 6 or fewer. That makes it easy to pick a face, cut the bone with a plane, offset a surface, or subtract the bone from another part.

![Four sample bones, one colour per face](preview/samples.png)

## What is in it

- 209 bones, one STEP file each, 596 MB in total
- 4 faces per bone (median), 50 at most (Sphenoid bone)
- Every file holds one closed, valid solid, except the sternum, which holds three (manubrium, body and xiphoid process)
- Every vertex of the source mesh, except the small fragments listed under Limits, lies within 0.5 mm of the surface (per bone in `bones.csv`)
- Units are millimetres. All bones share one coordinate system, so they fall into place when opened together

| Path | Content |
|---|---|
| `step/` | One STEP file per bone (AP214) |
| `bones.csv` | File, IDs, English and Korean name, number of solids and faces, distance from the scan, size, volume, source |
| `preview/` | Images |
| `NOTICE` | Credits for the source data |

Files are named `FJ3394_Sphenoid_bone.step`: the BodyParts3D file ID, then the English name. The same name appears as the part name inside CAD. The ear ossicles have no BodyParts3D ID, so they start with their FMA (Foundational Model of Anatomy) ID instead. The sternum file carries the IDs of its three parts.

<details><summary>More images</summary>

![Skull](preview/skull.png)
![Spine and ribs](preview/spine_ribs.png)
![Left hand](preview/hand.png)
![Left foot](preview/foot.png)

</details>

## How to use the files

1. Download the files you need from `step/`, or the whole set from the Releases page.
2. Open them in any CAD program that reads STEP, such as FreeCAD, CATIA, SolidWorks, NX, Fusion or Onshape. We checked them in FreeCAD 1.0.
3. To see several bones together, import them into one document without moving them.

## Limits

- Teeth and cartilage are not included.
- Small bumps and grooves may be smoothed out.
- Small fragments that are loose or hang by a thread in the source meshes of 7 bones are left out (distal phalanx of left little toe, distal phalanx of right little toe, ethmoid, frontal bone, left parietal bone, sternum, right parietal bone). The 0.5 mm figure does not count them.
- Some of the source meshes are coarse, and the bone can be no more detailed than its mesh.
- Faces join smoothly in most places, but not with continuous curvature (G2). Sharp ridges stay sharp.
- The coccyx is part of the sacrum file (`FJ3393_Sacrum.step`), as in the source.
- The right malleus, incus and stapes are mirror images of the left ones, not a separate scan.
- The ossicles come from a different person than the other bones and were moved into position.
- This is one adult male body. It does not show how bones vary between people.

For research, education and design practice. Not for diagnosis, treatment or surgical use.

## Sources and credit

- 203 bones: "BodyParts3D, © The Database Center for Life Science licensed under CC Attribution 4.0 International". Original data: https://dbarchive.biosciencedbc.jp/en/bodyparts3d/
- 6 ear ossicles: Sieber D. M. et al., *The OpenEar library of 3D models of the human temporal bone based on computed tomography and micro-slicing*, 2019, https://doi.org/10.5281/zenodo.1473724, CC BY 4.0

The meshes were changed: we converted them into NURBS solids. The providers of the original data do not endorse this work.

## License

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). You may use, change and share the files, also commercially, if you give credit and share your changed versions under the same license.

Credit line: "Human Bones as NURBS STEP Solids, CLD Inc., CC BY-SA 4.0. Based on BodyParts3D, © The Database Center for Life Science, and OpenEar (Sieber et al., 2019)."

Made by CLD Inc. Each release is archived on [Zenodo](https://zenodo.org) and gets its own DOI.
