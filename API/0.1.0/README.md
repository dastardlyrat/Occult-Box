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

These are research prototypes. Copy each block into a separate `.fx` file with
the filename shown. Examples 1–4 each use one full-screen pass. Put them in
[`black_wand/effects/`](../../black_wand/effects/), keeping the adjacent
`black_wand/header/` directory intact. Examples 1 and 2 only need the
`ReShade.fxh` supplied by your ReShade installation. Examples 3 and 4 also use
the existing [LoopSafe header](../../black_wand/header/MIXSR_API_LoopSafe.fxh).
[Prism Wake](#5-prism-wake-ob_prismwakefx) uses both projects' APIs and has a
different install path. Reload effects, check the compiler log, and enable
one `OB_` technique at a time.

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

**Checks for examples 1–4:** Include expansion, entry-point references, and
scalar math for the first three; circular hue distance, hue selection, and
weighted brightness for Color Beacon. Examples 1–4 have not been compiled in
ReShade or visually tested.

### 5. Prism Wake: `OB_PrismWake.fx`

**[Jump to the full Prism Wake code](#full-prism-wake-shader-code)**

Prism Wake is a four-pass experiment in hue-selective screen-space bounce.
It can carry amber from a visible sign onto a nearby wall while leaving blue
donors out of the bounce. Hue filtering happens before the two ray providers'
colors mix.

**Install.** Follow the [Lunar-Flower Twin Lanterns API 0.1.0 setup](https://github.com/alia-june/Lunar-Flower/blob/2eb2d535727cb522f9cef7c4a307b9140fe199b4/Twin-Lanterns/API/0.1.0/README.md#install-and-include)
to install its shared include package. In the same ReShade shader tree,
keep the Occult Box [LoopSafe header](../../black_wand/header/MIXSR_API_LoopSafe.fxh)
in `Shaders/black_wand/header/`. Save the code below as
`Shaders/camera_obscura/effects/OB_PrismWake.fx`, next to Twin Lanterns'
`camera_obscura/api/` and `camera_obscura/header/` directories. Enable
`OB_PrismWake` with other indirect-light effects off. The prototype expects
an SDR input and a usable depth buffer.

**Try it.** Use **Source / Final** in a stationary scene with a warm sign near
a neutral wall. Start in **All donor hues**, then switch to **Selected hue**
with the amber swatch. **Added Light** shows the contribution alone;
**Accepted Evidence** helps diagnose missing donor support. Keep the default
two-direction budget for the first test.

| Library | What it does in this example |
| --- | --- |
| Occult Box | `MIXSR_FloatModNoWarn` wraps hue differences and compass headings; `MIXSR_IntModNoWarn` wraps direction indices; `MIXSR_SafePowNonNegative` shapes donor intensity; `MIXSR_Float3ModNoWarn` drives the evidence colors. |
| Lunar-Flower | Twin Lanterns builds per-provider transport evidence, reconstructs it across and down using surface agreement, then bounds the light added per channel. |

#### Full Prism Wake shader code

```hlsl
// Prism Wake: hue-selective screen-space bounce, research prototype.
#include "ReShade.fxh"
#include "../api/CAMERA_OBSCURA_API_TwinLanternComposite.fxh"
#include "../../black_wand/header/MIXSR_API_LoopSafe.fxh"

uniform int PW_View <
    ui_type = "combo"; ui_label = "View";
    ui_items = "Final\0Source / Final\0Added Light\0Accepted Evidence\0Reconstruction\0Limit Check\0";
> = 0;
uniform int PW_Mode <
    ui_type = "combo"; ui_label = "Donor palette";
    ui_items = "All donor hues\0Selected hue\0";
> = 0;
uniform float3 PW_Key < ui_type = "color"; ui_label = "Selected donor hue"; > = float3(1.0, 0.38, 0.07);
uniform float PW_Width < ui_type = "slider"; ui_label = "Hue cone (degrees)";
    ui_min = 8.0; ui_max = 100.0; ui_step = 1.0; > = 40.0;
uniform float PW_Response < ui_type = "slider"; ui_label = "Donor brightness curve";
    ui_min = 0.25; ui_max = 3.0; ui_step = 0.05; > = 0.7;
uniform float PW_Heading < ui_type = "slider"; ui_label = "Compass heading (45-degree steps)";
    ui_min = 0.0; ui_max = 360.0; ui_step = 45.0; > = 0.0;
uniform int PW_Directions < ui_type = "combo"; ui_label = "Direction budget";
    ui_items = "Two opposite directions\0Four compass directions\0";
> = 0;
uniform float PW_Distance < ui_type = "slider"; ui_label = "Ray reach (pixels)";
    ui_min = 4.0; ui_max = 24.0; ui_step = 1.0; > = 18.0;
uniform float PW_Strength < ui_type = "slider"; ui_label = "Bounce strength";
    ui_min = 0.0; ui_max = 4.0; ui_step = 0.02; > = 1.4;
uniform float PW_Limit < ui_type = "slider"; ui_label = "Maximum added light per channel";
    ui_min = 0.0; ui_max = 0.35; ui_step = 0.005; > = 0.18;

texture2D PW_RawTex { Width = BUFFER_WIDTH; Height = BUFFER_HEIGHT; Format = RGBA16F; };
texture2D PW_HorizontalTex { Width = BUFFER_WIDTH; Height = BUFFER_HEIGHT; Format = RGBA16F; };
texture2D PW_VerticalTex { Width = BUFFER_WIDTH; Height = BUFFER_HEIGHT; Format = RGBA16F; };
sampler2D PW_Raw {
    Texture = PW_RawTex; MinFilter = POINT; MagFilter = POINT; MipFilter = POINT;
    AddressU = CLAMP; AddressV = CLAMP;
};
sampler2D PW_Horizontal {
    Texture = PW_HorizontalTex; MinFilter = POINT; MagFilter = POINT; MipFilter = POINT;
    AddressU = CLAMP; AddressV = CLAMP;
};
sampler2D PW_Vertical {
    Texture = PW_VerticalTex; MinFilter = POINT; MagFilter = POINT; MipFilter = POINT;
    AddressU = CLAMP; AddressV = CLAMP;
};

float PW_Hue(float3 c)
{
    return degrees(atan2(1.7320508 * (c.g - c.b), 2.0 * c.r - c.g - c.b));
}

float PW_AcceptHue(float3 donor, float3 key)
{
    if (PW_Mode != 1)
        return 1.0;
    float keyChroma = max(key.r, max(key.g, key.b)) - min(key.r, min(key.g, key.b));
    if (keyChroma < 0.02)
        return 1.0; // A neutral swatch has no hue to isolate.
    float donorChroma = max(donor.r, max(donor.g, donor.b)) - min(donor.r, min(donor.g, donor.b));
    if (donorChroma <= 0.025)
        return 0.0;
    float delta = PW_Hue(donor) - PW_Hue(key);
    float distance = abs(MIXSR_FloatModNoWarn(delta + 180.0, 360.0) - 180.0);
    float width = clamp(PW_Width, 8.0, 100.0);
    return (1.0 - smoothstep(width * 0.5, width, distance)) * smoothstep(0.025, 0.13, donorChroma);
}

void PW_AddProvider(float3 donor, float admittedWeight, float rayEvidence,
                    inout float3 colorSum, inout float evidenceSum)
{
    if (admittedWeight <= 0.0 || rayEvidence <= 0.0)
        return;
    donor = saturate(donor);
    float weight = saturate(admittedWeight) * saturate(rayEvidence) * PW_AcceptHue(donor, saturate(PW_Key));
    float peak = max(donor.r, max(donor.g, donor.b));
    float power = MIXSR_SafePowNonNegative(peak, clamp(PW_Response, 0.25, 3.0));
    float gain = peak > 0.0001 ? power / peak : 0.0;
    colorSum += donor * gain * weight;
    evidenceSum += weight;
}

float4 PW_TransportPS(float4 pos : SV_Position, float2 uv : TEXCOORD) : SV_Target
{
    if (PW_Strength <= 0.0 && PW_View <= 1)
        return float4(0.0, 0.0, 0.0, 0.0);
    CAMERA_OBSCURA_SurfaceGuide receiver = CAMERA_OBSCURA_API_BuildTL08Guide(uv);
    if (receiver.valid <= 0.0)
        return float4(0.0, 0.0, 0.0, 0.0);
    int heading = (int)floor(MIXSR_FloatModNoWarn(PW_Heading + 22.5, 360.0) / 45.0);
    int count = PW_Directions == 1 ? 4 : 2;
    int stride = PW_Directions == 1 ? 2 : 4;
    float3 colorSum = float3(0.0, 0.0, 0.0);
    float evidenceSum = 0.0;
    [loop]
    for (int i = 0; i < count; ++i)
    {
        int index = MIXSR_IntModNoWarn(heading + i * stride, 8);
        CAMERA_OBSCURA_API_TwinLanternTransportEvidence t =
            CAMERA_OBSCURA_API_BuildTwinLanternTransportEvidence(
                uv, float(index), CAMERA_OBSCURA_API_TL45_INPUT_LIVE,
                CAMERA_OBSCURA_API_TL07_MODE_COMPLEMENTARY,
                clamp(PW_Distance, 4.0, 24.0), 0.16, 0.0005, 0.0035);
        PW_AddProvider(t.dda_donor_rgb, t.dda_normalized_weight, t.evidence_strength, colorSum, evidenceSum);
        PW_AddProvider(t.march_donor_rgb, t.march_normalized_weight, t.evidence_strength, colorSum, evidenceSum);
    }
    if (evidenceSum <= 0.000001)
        return float4(0.0, 0.0, 0.0, 0.0);
    return float4(saturate(colorSum / evidenceSum), saturate(evidenceSum / float(count)));
}

bool PW_OnScreen(float2 uv)
{
    return uv.x >= 0.0 && uv.y >= 0.0 && uv.x < 1.0 && uv.y < 1.0;
}

float4 PW_ResolveAxis(float2 uv, float2 offset, sampler2D field)
{
    float4 mid = tex2Dlod(field, float4(uv, 0.0, 0.0));
    CAMERA_OBSCURA_SurfaceGuide center = CAMERA_OBSCURA_API_BuildTL08Guide(uv);
    if (center.valid <= 0.0)
        return float4(0.0, 0.0, 0.0, 0.0);
    float2 minusUV = uv - offset;
    float2 plusUV = uv + offset;
    float4 minusValue = float4(0.0, 0.0, 0.0, 0.0);
    float4 plusValue = float4(0.0, 0.0, 0.0, 0.0);
    CAMERA_OBSCURA_SurfaceGuide minusGuide = CAMERA_OBSCURA_API_DefaultTL08Guide();
    CAMERA_OBSCURA_SurfaceGuide plusGuide = CAMERA_OBSCURA_API_DefaultTL08Guide();
    float minusAvailable = 0.0;
    float plusAvailable = 0.0;
    if (PW_OnScreen(minusUV))
    {
        minusAvailable = 1.0;
        minusValue = tex2Dlod(field, float4(minusUV, 0.0, 0.0));
        minusGuide = CAMERA_OBSCURA_API_BuildTL08Guide(minusUV);
    }
    if (PW_OnScreen(plusUV))
    {
        plusAvailable = 1.0;
        plusValue = tex2Dlod(field, float4(plusUV, 0.0, 0.0));
        plusGuide = CAMERA_OBSCURA_API_BuildTL08Guide(plusUV);
    }
    CAMERA_OBSCURA_API_TL08ResolveEvidence r = CAMERA_OBSCURA_API_ResolveTL08Axis(
        minusValue, mid, plusValue, minusGuide, center, plusGuide,
        minusAvailable, plusAvailable, 0.005, 0.80, 1.0);
    return float4(r.resolved_rgb, r.trusted_weight);
}

float4 PW_HorizontalPS(float4 pos : SV_Position, float2 uv : TEXCOORD) : SV_Target
{
    if (PW_Strength <= 0.0 && PW_View <= 1)
        return float4(0.0, 0.0, 0.0, 0.0);
    return PW_ResolveAxis(uv, float2(BUFFER_RCP_WIDTH, 0.0), PW_Raw);
}
float4 PW_VerticalPS(float4 pos : SV_Position, float2 uv : TEXCOORD) : SV_Target
{
    if (PW_Strength <= 0.0 && PW_View <= 1)
        return float4(0.0, 0.0, 0.0, 0.0);
    return PW_ResolveAxis(uv, float2(0.0, BUFFER_RCP_HEIGHT), PW_Horizontal);
}

float3 PW_EvidenceColor(float evidence)
{
    // Periodic false-color ramp: low evidence blue, high evidence warm.
    float e = saturate(evidence);
    float phase = (1.0 - e) * 0.67;
    float3 offsets = float3(0.0, 2.0 / 3.0, 1.0 / 3.0);
    float3 period = float3(1.0, 1.0, 1.0);
    float3 wrap = MIXSR_Float3ModNoWarn(offsets + phase, period);
    return lerp(float3(0.03, 0.03, 0.03), saturate(abs(wrap * 6.0 - 3.0) - 1.0), smoothstep(0.0, 0.3, e));
}

float4 PW_CompositePS(float4 pos : SV_Position, float2 uv : TEXCOORD) : SV_Target
{
    float4 source = tex2Dlod(ReShade::BackBuffer, float4(uv, 0.0, 0.0));
    if (PW_Strength <= 0.0 && PW_View <= 1)
        return source;
    float4 field = tex2Dlod(PW_Vertical, float4(uv, 0.0, 0.0));
    CAMERA_OBSCURA_SurfaceGuide guide = CAMERA_OBSCURA_API_BuildTL08Guide(uv);
    CAMERA_OBSCURA_API_TL09CompositeEvidence c = CAMERA_OBSCURA_API_BuildTL09Composite(
        source.rgb, field.rgb, field.a, guide.valid, 1.0,
        clamp(PW_Strength, 0.0, 4.0), clamp(PW_Limit, 0.0, 0.35));
    if (PW_View == 2)
        return float4(saturate(c.bounded_contribution_rgb * 5.0), source.a);
    if (PW_View == 3)
        return float4(PW_EvidenceColor(tex2Dlod(PW_Raw, float4(uv, 0.0, 0.0)).a), source.a);
    if (PW_View == 4)
    {
        float raw = tex2Dlod(PW_Raw, float4(uv, 0.0, 0.0)).a;
        return float4(raw, field.a, guide.valid * 0.25, source.a);
    }
    if (PW_View == 5)
    {
        if (guide.valid <= 0.0)
            return float4(0.11, 0.13, 0.22, source.a);
        if (c.bounds_valid <= 0.0)
            return float4(1.0, 0.06, 0.04, source.a);
        return float4(0.12, 0.30 + 0.60 * c.application, 0.20, source.a);
    }
    if ((PW_View == 1 && uv.x < 0.5) || c.application <= 0.0)
        return source;
    return float4(c.final_rgb, source.a);
}

technique OB_PrismWake
{
    pass Transport { VertexShader = PostProcessVS; PixelShader = PW_TransportPS; RenderTarget = PW_RawTex; }
    pass ResolveAcross { VertexShader = PostProcessVS; PixelShader = PW_HorizontalPS; RenderTarget = PW_HorizontalTex; }
    pass ResolveDown { VertexShader = PostProcessVS; PixelShader = PW_VerticalPS; RenderTarget = PW_VerticalTex; }
    pass Composite { VertexShader = PostProcessVS; PixelShader = PW_CompositePS; }
}
```

**Checked:** The ReShade FX compiler front end accepted all four passes and
emitted HLSL using the two pinned include sets. Scalar checks covered hue
wraparound, direction schedules, donor isolation, and light bounds. Graphics
backend compilation, in-game visuals, and frame time are untested. Start at
1080p; the prototype uses three full-resolution RGBA16F targets. It cannot
see hidden or off-screen geometry. This is a consumer example, not an
addition to the generated effect inventory.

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
