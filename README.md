# Vodka Legacy

Vodka Legacy is an independent compatibility fork for older Direct3D 12 GPUs without native mesh shaders, hardware ray tracing or barycentrics support. It adds compute-based mesh shader emulation, no-barycentrics and non-ray-tracing paths for NVIDIA Volta and Pascal, AMD RDNA 1, Polaris and Vega, and other older cards, and keeps its own release numbering.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [VodkaLegacy-x64.7z](../../releases) | Extract → run `vodka-continued-launcher.exe` |

Extract the whole package into its own fresh writable directory and keep the runtime, launcher, DLLs and shader folders together. Do not combine files from different releases, and keep your saves and a working previous installation as a fallback. Game files are not included.

## First launch

- Open the included launcher, select your game directory, and start with default settings: **1664×936**, **XeSS Balanced**, and 2× frame generation where supported. Leave memory budgets on automatic. Restart after changing resolution or frame generation.
- Recommended first run: in **Settings → Advanced**, leave **Lazy Pipeline Compilation** off, click **Prepare Shaders**, wait for it to finish, then click **Play**. Keep the cache between runs.
- To start sooner, enable **Lazy Pipeline Compilation** and click **Play** directly. Entering a new area can briefly reduce FPS while new pipelines compile.
- For a base FPS comparison, use 1280×720 with frame generation off.
- If performance drops after a GPU failure, check **Settings → Advanced** for automatic GPU crash details. Turning automatic hardware DRED off helped one GTX 1070 user but reduces diagnostic evidence; it is not a universal fix.
- NVIDIA users who do not want driver profile changes can select **Leave driver settings unchanged** under the shader heap request in Settings.

### Command line

From PowerShell in the extracted folder, replace the example path with the folder containing `game_scarlett_master.exe`:

```powershell
$game = 'D:\Games\YourGame'
$env:LARP_CACHE_DIR = Join-Path $PWD 'cache'
$env:LARP_SHADER_REPLACE = Join-Path $PWD 'shader-replace'
.\vodka.exe prepare-shaders "$game"
if ($LASTEXITCODE -eq 0) {
    .\Play-LARP-NoMesh.cmd -GameExe "$game\game_scarlett_master.exe"
}
```

Add `--jobs 4` to the preparation command if memory is tight. `LARP_LAZY_PIPELINES=1` defers unseen graphics pipelines and `LARP_NO_HOLD=1` releases the startup menu input hold; neither removes all loading or compilation stalls. For a D3D12 crash, run `Play-LARP-NoMesh.cmd -DebugDred` from the extracted folder; the debug layer needs Windows Graphics Tools.

## Compatibility

- AMD Polaris (RX 470/480/570/580/590), Vega, RDNA 1 and 4 GB Pascal cards still need hardware verification and are not uniformly fixed. Keep a known-good older build and roll back if a new release is unplayable on your card.
- AMD users should keep the default shader compatibility settings. A reported RX 5700 XT case of corrupt generated frames was removed by turning frame generation off; that is not a confirmed fix for geometry corruption or hangs.
- XeSS frame generation depends on the GPU and driver; Intel recommends Radeon RX 6000 or newer on AMD systems.
- Physical hardware validation remains limited. This is not a universal speedup or stability claim.
- Do not run untrusted PowerShell scripts posted in issues.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Slow first launch | Let shader and pipeline preparation finish, then compare the same scene after restarting with the same cache. |
| Low FPS or input lag | Turn frame generation off, check native FPS, then try 1280×720. Leave memory budgets on automatic for the first run. |
| Missing geometry, flicker or crashes | Record the scene, GPU, VRAM, driver, build and settings. Include a screenshot and the latest log from `logs/` when using the command launcher. |

## What's in this repository

- `patches/` — the LARP NoMesh compatibility patch series and its `series.txt` order.
- `tools/` — integration, benchmarking, lighting and packaging scripts used with the patch series and the preserved LARP source.
- `examples/` — the `Play-LARP-NoMesh.cmd` and `Launch-LARP-NoMesh.ps1` launcher examples.
- `apply.ps1` — applies the patch series to a source checkout.

## License

GPL-3.0-or-later, matching upstream LARP and Darner.
