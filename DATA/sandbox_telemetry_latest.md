# sandbox_telemetry_parse — 2026-12-11 21:35:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4332651 lines=9743
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9543 |
| `store_fuse_start` | 182 |
| `egress_tunnel` | 13 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 9543} |
| `chromeGpuPssKb` | {'int': 9543} |
| `chromeOtherPssKb` | {'int': 9543} |
| `chromeProcesses` | {'int': 9543} |
| `chromeProfiles` | {'int': 9543} |
| `chromeRendererMaxPssKb` | {'int': 9543} |
| `chromeRendererPssKb` | {'int': 9543} |
| `chromeRenderers` | {'int': 9543} |
| `chromeTabs` | {'int': 9543} |
| `chromeTabsProbedProfiles` | {'int': 9543} |
| `chromeUtilityPssKb` | {'int': 9543} |
| `desktopPssKb` | {'int': 9543} |
| `hostPssKb` | {'int': 9543} |
| `kind` | {'str': 9543} |
| `memAvailableKb` | {'int': 9543} |
| `memTotalKb` | {'int': 9543} |
| `otherPssKb` | {'int': 9543} |
| `processes` | {'int': 9543} |
| `pssFallbackProcesses` | {'int': 9543} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 182} |
| `kind` | {'str': 182} |
| `source` | {'str': 182} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
