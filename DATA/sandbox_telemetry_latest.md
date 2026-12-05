# sandbox_telemetry_parse — 2026-12-05 10:42:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1288949 lines=2860
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2848 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2848} |
| `chromeGpuPssKb` | {'int': 2848} |
| `chromeOtherPssKb` | {'int': 2848} |
| `chromeProcesses` | {'int': 2848} |
| `chromeProfiles` | {'int': 2848} |
| `chromeRendererMaxPssKb` | {'int': 2848} |
| `chromeRendererPssKb` | {'int': 2848} |
| `chromeRenderers` | {'int': 2848} |
| `chromeTabs` | {'int': 2848} |
| `chromeTabsProbedProfiles` | {'int': 2848} |
| `chromeUtilityPssKb` | {'int': 2848} |
| `desktopPssKb` | {'int': 2848} |
| `hostPssKb` | {'int': 2848} |
| `kind` | {'str': 2848} |
| `memAvailableKb` | {'int': 2848} |
| `memTotalKb` | {'int': 2848} |
| `otherPssKb` | {'int': 2848} |
| `processes` | {'int': 2848} |
| `pssFallbackProcesses` | {'int': 2848} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
