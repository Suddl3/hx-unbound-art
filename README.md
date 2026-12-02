# HX Unbound Art

Optional art packs for [HX Edit Unbound](https://github.com/Suddl3/hx-edit-unbound) and [HX Unbound Floor](https://github.com/Suddl3/hx-unbound-floor). This repository holds the packs' descriptions; the pictures themselves are in [Releases](../../releases).

These packs live in their own repository, so the editor and the firmware don't depend on them.

## Real-gear pack

3D pictures of the real amps, cabs and pedals behind Line 6's models, used when **Real gear names** is on. The pack has 270 renders covering 191 products. Each comes at 1024 px, square, on a transparent background, and is named by the same render id as the editor's 3D set (`bass_agua51.png`).

| Download | What's in it |
|---|---|
| `real-gear-named.zip` | With the real brand lettering and logos |
| `real-gear-plain.zip` | The same pictures with no lettering or logos |

**Models the pack doesn't cover** keep the editor's normal 3D picture: Line 6's own designs, utilities, and legacy icons that stand for many pedals. [`real-gear-map.csv`](real-gear-map.csv) lists every one of the 422 renders, with its real product and whether the pack has new art for it.

### With HX Edit Unbound

Unzip a pack anywhere on your PC. Then point the editor's `realGearArt` setting at the folder (or at the unzipped `named` / `plain` folder), and turn on **Real gear names**. Focus View, the Workbench and HX Edit's block icons then show the real gear. A one-click download in the editor is planned.

### On the Floor

The Floor's picture store can use the pack too. See [Gear pictures on the Floor](https://github.com/Suddl3/hx-unbound-floor/blob/main/helix-floor/docs/PICTURES.md#real-gear-pictures-when-real-gear-names-are-chosen): build the models folder with the pack first and the 3D set after it, then write the store.

## About these pictures

- **They are AI-generated renders, not photographs.** They were made from text descriptions, some with reference photos as a guide. No photograph is included here.
- **Names, logos and product designs belong to their owners.** This project is not affiliated with or endorsed by any of them, or by Line 6 / Yamaha Guitar Group. The names identify which real product a Line 6 model is based on.
- **If you own a mark shown here and want it removed,** open an issue and it will be taken down.

Licence: not chosen yet.
