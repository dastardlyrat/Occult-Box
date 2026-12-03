# Occult Box API 0.1.0

Occult Box API 0.1.0 begins a versioned description of the interfaces already
present in the Occult Box ReShade FX source. It documents two surfaces:

1. the **effect interface** exposed to ReShade users through techniques,
   uniforms, defaults, labels, tooltips, and diagnostics;
2. the **include interface** exposed to shader authors through family-local
   `.fxh` declarations and include relationships.

> **Status: documentation draft.** The extracted surface is public and
> inspectable, but this directory does not yet promise that every visible
> helper is a stable consumer API. It is not a binary ABI. The source has not
> been clean-compiled as one complete public package during this documentation
> pass, and live visual acceptance remains pending.

## Documentation map

- [Effect interface reference](EFFECTS.md) — all loadable techniques and their
  source-declared uniform controls.
- [Include surface](INCLUDES.md) — all headers, compatibility classes, hashes,
  and the explicitly named loop-safety API candidate.
- [Machine-readable symbol index](SYMBOLS.json) — declarations, source lines,
  include edges, resource-use evidence, hashes, and family summaries.
- [Source manifest](MANIFEST.json) — source baseline, counts, file hashes, and
  validation boundary.
- [`VERSION`](VERSION) — the directory's literal API version marker.
- [How to: example shaders](#how-to-example-shaders) — copyable ReShade FX examples.

## Architecture

```mermaid
flowchart LR
    A["ReShade back buffer"] --> E["Family .fx effect"]
    D["ReShade depth when available"] --> E
    U["Uniform controls and debug selectors"] --> E
    E --> H["Family-local header closure"]
    H --> S["Shared miXSR helpers and adapters"]
    S --> P["Pixel shader and technique passes"]
    E --> P
    P --> O["Final image or diagnostic view"]
```

The ownership boundary is the family. Each effect lives in a family's
`effects/` directory and resolves relative includes from that family's
`header/` directory. The current API documentation does not flatten or merge
those namespaces because same-named headers may be duplicated, adapted, or
family-specific.

## Interface layers

| Layer | Consumer | Current promise |
|---|---|---|
| Technique names | ReShade preset and UI | Extracted and version-recorded; compatibility policy still draft. |
| Uniform names/defaults | Presets, users, and effect authors | Extracted from current source; annotations may be absent. |
| Diagnostic views | Users and developers | Source-visible behavior; target-game meaning remains runtime-dependent. |
| `MIXSR_API_LoopSafe.fxh` | Shader authors | Named API candidate; three byte-identical copies; not yet frozen. |
| `miXSR_shared_*` and adapters | Family implementations | Shared/support surface; visible but not yet version-promised. |
| Other family headers | Family implementations | Internal surface; direct consumer coupling is discouraged. |

This classification is deliberately conservative. A readable function is not
automatically a supported contract, and the presence of `API` in a filename
does not substitute for an accepted compatibility policy.

## Effect lifecycle

1. ReShade discovers one `.fx` file and its technique.
2. The effect loads its relative family-local include closure.
3. Uniforms provide user controls, debug routing, and fixed defaults.
4. The technique binds one or more passes to shader entrypoints.
5. The shader reads the back buffer and, where its resolved source closure
   literally requests it, ReShade depth.
6. The effect returns either a final composite or a diagnostic view.

The generated effect reference records this lifecycle's declarations. It does
not infer a preset order or claim that combining every technique is safe or
useful.

## Include lifecycle

```text
family/effects/Effect.fx
  -> family/header/umbrella-or-domain.fxh
     -> family/header/adapters-and-shared-helpers.fxh
        -> ReShade.fxh supplied by the target installation
```

Local includes must resolve inside the repository. `ReShade.fxh` is an
external installation dependency and is intentionally not vendored here.

## Named loop-safety API candidate

Three families contain byte-identical `MIXSR_API_LoopSafe.fxh` copies. The
header exposes seven source-level helpers for bounded modulo, nonnegative
power, and a ray-march loop-miss diagnostic. Their exact signatures and
source-supported behavior are listed in [INCLUDES.md](INCLUDES.md).

The draft does **not** yet answer whether these copies should remain per-family,
move to a single shared package, gain a namespace/version macro, or become a
frozen contract. Those are canon decisions, not facts recoverable from the
current tree.

## Installation and use

Install Occult Box as described by the [root README](../../README.md), keeping
each family's `effects/` and `header/` directories together. The `API/0.1.0`
directory is documentation and tooling metadata; copying it into ReShade's
shader search path is not required.

For preset authors, use the technique and uniform spellings recorded in
[EFFECTS.md](EFFECTS.md). For shader authors, prefer the family effect or an
existing family umbrella header. Direct inclusion of internal headers couples
the consumer to the current implementation layout.

<a name="how-to-three-tiny-shaders"></a>

## How to: example shaders

These are teaching prototypes. Each example has one full-screen pass and one
adjustable control. Copy each block into a separate `.fx` file with the filename
shown. Put the files in [`black_wand/effects/`](../../black_wand/effects/),
keeping the adjacent `black_wand/header/` directory intact. The first two examples
only need the `ReShade.fxh` supplied by your ReShade installation. The last two
also use the existing [LoopSafe header](../../black_wand/header/MIXSR_API_LoopSafe.fxh).
Reload effects, check the compiler log, and enable one `OB_` technique at a time.

### 1. Grayscale slider: `OB_01_Grayscale.fx`

Sample the back buffer and blend toward grayscale. Set strength to **0** for
the original image or **1** for grayscale. The example operates on sampled RGB;
it does not perform a color-space conversion.

```hlsl
// Occult Box teaching example: read color and expose one control.
#include "ReShade.fxh"

uniform float OB_GrayStrength <
    ui_type = "slider";
    ui_label = "Grayscale strength";
    ui_min = 0.0; ui_max = 1.0; ui_step = 0.05;
> = 0.5;

float4 OB_GrayscalePS(float4 pos : SV_Position, float2 uv : TEXCOORD) : SV_Target
{
    float4 scene = tex2D(ReShade::BackBuffer, uv);
    // Luma-style weights on the sampled RGB, not a color-management transform.
    float gray = dot(scene.rgb, float3(0.2126, 0.7152, 0.0722));
    return float4(lerp(scene.rgb, float3(gray, gray, gray), OB_GrayStrength), scene.a);
}

technique OB_Grayscale
{
    pass
    {
        VertexShader = PostProcessVS;
        PixelShader = OB_GrayscalePS;
    }
}
```

### 2. Split-screen depth preview: `OB_02_DepthPreview.fx`

The left half shows the scene; the right half shows linearized depth at its
original screen coordinates. Look for scene shapes and silhouettes. Lower the
gain if the depth image clips white. If the image stays flat or misaligned,
check the selected depth input and its orientation in ReShade or Depth Oracle.
This is a brightness preview, not a distance measurement or a depth validity test.

```hlsl
// Occult Box teaching example: inspect the configured ReShade depth input.
#include "ReShade.fxh"

uniform float OB_DepthGain <
    ui_type = "slider";
    ui_label = "Depth display gain";
    ui_min = 1.0; ui_max = 32.0; ui_step = 0.5;
> = 8.0;

float4 OB_DepthPreviewPS(float4 pos : SV_Position, float2 uv : TEXCOORD) : SV_Target
{
    // Left shows scene color. Right shows depth sampled at the same screen UV.
    if (uv.x < 0.5)
        return tex2D(ReShade::BackBuffer, uv);

    float shown = saturate(ReShade::GetLinearizedDepth(uv) * OB_DepthGain);
    return float4(shown, shown, shown, 1.0);
}

technique OB_DepthPreview
{
    pass
    {
        VertexShader = PostProcessVS;
        PixelShader = OB_DepthPreviewPS;
    }
}
```

### 3. LoopSafe checkerboard: `OB_03_LoopSafeTiles.fx`

Set tiles per axis to **2**. The top-left and bottom-right tiles should be violet,
with gold in the other two corners. The helper alternates colors using small,
nonnegative integer inputs. This example replaces the whole image, needs no depth
input, and does not assume the helper is a stable contract.

```hlsl
// Occult Box teaching example: call a family-local draft API helper.
#include "ReShade.fxh"
#include "../header/MIXSR_API_LoopSafe.fxh"

uniform int OB_TileCount <
    ui_type = "slider";
    ui_label = "Tiles per axis";
    ui_min = 2; ui_max = 32; ui_step = 1;
> = 8;

float4 OB_LoopSafeTilesPS(float4 pos : SV_Position, float2 uv : TEXCOORD) : SV_Target
{
    int count = clamp(OB_TileCount, 2, 32);
    int x = min(count - 1, (int)floor(saturate(uv.x) * count));
    int y = min(count - 1, (int)floor(saturate(uv.y) * count));
    int parity = MIXSR_IntModNoWarn(x + y, 2);
    float3 ink = float3(0.10, 0.07, 0.17);
    float3 gold = float3(0.91, 0.72, 0.30);
    return float4(lerp(ink, gold, (float)parity), 1.0);
}

technique OB_LoopSafeTiles
{
    pass
    {
        VertexShader = PostProcessVS;
        PixelShader = OB_LoopSafeTilesPS;
    }
}
```

### 4. Color Beacon: `OB_04_ColorBeacon.fx`

Use the color swatch to keep matching hues vivid while muting the rest of the
frame. Try the default amber on a scene with colored switches or markers, then
widen **Hue width** if nearby shades are missed. A gray swatch bypasses the effect.

The shader calls Occult Box's draft `MIXSR_FloatModNoWarn` helper to wrap hue
differences and select the shortest distance around the color wheel. For example,
signed hue angles of **179°** and **−179°** are only **2°** apart. Near-neutral
pixels are not selected. No depth input or extra render pass is needed. A HUD
already in the sampled frame is affected too.

```hlsl
#include "ReShade.fxh"
#include "../header/MIXSR_API_LoopSafe.fxh"

uniform float3 OB_BeaconColor <
    ui_type = "color";
    ui_label = "Beacon color";
> = float3(1.0, 0.60, 0.12);

uniform float OB_BeaconWidth <
    ui_type = "slider";
    ui_label = "Hue width";
    ui_min = 5.0; ui_max = 75.0; ui_step = 1.0;
> = 25.0;

float OB_BeaconHueDegrees(float3 rgb)
{
    float x = 2.0 * rgb.r - rgb.g - rgb.b;
    float y = 1.7320508 * (rgb.g - rgb.b);
    return degrees(atan2(y, x));
}

float4 OB_ColorBeaconPS(float4 pos : SV_Position, float2 uv : TEXCOORD) : SV_Target
{
    float4 scene = tex2D(ReShade::BackBuffer, uv);
    const float3 weights = float3(0.2126, 0.7152, 0.0722);
    float luma = dot(scene.rgb, weights);
    float grayKey = dot(OB_BeaconColor, weights);
    float3 chroma = scene.rgb - float3(luma, luma, luma);
    float3 key = OB_BeaconColor - float3(grayKey, grayKey, grayKey);
    float keyLength = length(key);

    // A gray swatch has no hue. Leave the picture alone.
    if (keyLength < 0.02)
        return scene;

    float chromaLength = length(chroma);
    float keepColor = 0.0;
    if (chromaLength > 0.025)
    {
        float delta = OB_BeaconHueDegrees(chroma) - OB_BeaconHueDegrees(key);
        // Wrap to [-180, 180) using Occult Box, then take its magnitude.
        float distance = abs(MIXSR_FloatModNoWarn(delta + 180.0, 360.0) - 180.0);
        float hueMatch = 1.0 - smoothstep(OB_BeaconWidth * 0.5, OB_BeaconWidth, distance);
        keepColor = hueMatch * smoothstep(0.025, 0.10, chromaLength);
    }
    float3 muted = lerp(scene.rgb, float3(luma, luma, luma), 0.82);
    return float4(lerp(muted, scene.rgb, keepColor), scene.a);
}

technique OB_ColorBeacon
{
    pass
    {
        VertexShader = PostProcessVS;
        PixelShader = OB_ColorBeaconPS;
    }
}
```

**Checked:** Include expansion, entry-point references, and scalar math for the
first three examples. Color Beacon was checked for circular hue distance, hue
selection, and weighted brightness in scalar arithmetic. ReShade FX compilation and in-game visuals
remain unverified. These snippets are not counted in the generated inventory.

## Diagnostics and failure behavior

- If a local include cannot be resolved, documentation validation fails.
- If an effect has no technique or multiple techniques, the current one-effect
  / one-technique invariant fails.
- If the generated symbol inventory or references drift from source,
  `tools/build_api_docs.py --check` fails.
- If the three named API-candidate copies diverge, validation fails rather than
  selecting one silently.
- A source-level depth reference only establishes that the effect requests
  depth. Invalid, reversed, unavailable, or target-incompatible depth remains a
  runtime condition.
- Shader compilation errors, backend-specific warnings, excessive frame cost,
  or bad visual output are outside static documentation validation and must be
  preserved as runtime evidence.

## Versioning and compatibility policy

`0.1.0` is a documentation baseline, not a declaration that all 126 headers
are stable. Before this becomes a compatibility contract, the project should
accept:

1. the supported technique and uniform policy;
2. the include entrypoints consumers may depend upon;
3. the status of duplicated family-local shared headers;
4. the treatment of shader structs, resources, and helper functions;
5. breaking-change and deprecation rules;
6. a complete license basis for redistribution and reuse.

Until those decisions are recorded, changes to visible helpers may still be
breaking in practice even though they do not violate an accepted stability
guarantee.

## Licensing boundary

This documentation does not create or replace license terms. The current root
README records that some source headers refer to
`LICENSE-SOURCE-AVAILABLE-RESHADE-ONLY.txt`, but that file is absent and no
project-wide license file is bundled. Consumers must not infer permission from
the existence of API documentation.

## Rebuild and validate

From the repository root:

```powershell
python -B tools/build_api_docs.py
python -B tools/validate_api_docs.py
```

The builder deterministically refreshes `SYMBOLS.json`, `MANIFEST.json`,
`EFFECTS.md`, and `INCLUDES.md`. The validator checks document presence,
generated-file currency, source counts, technique coverage, local include
resolution, named-API copy identity, root README linkage, source hashes, and
the recorded source commit.

## Validation boundary

Static checks establish only source presence, current hashes, declaration
coverage, local include resolution, generated-document currency, and stated
classification. They do not establish clean ReShade compilation, graphics
backend compatibility, numerical correctness, target-game depth behavior,
runtime safety, performance, preset quality, effect ordering, or live visual
acceptance.

## Rollback

This API pass adds documentation and deterministic tooling; it does not modify
shader source. Rollback consists of removing `API/0.1.0`, removing the API link
from the root README, and removing the two API documentation tools. Re-run the
repository's prior source checks afterward. Do not roll back source files to
undo documentation-only changes.
