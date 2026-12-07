# sandbox_telemetry_parse — 2026-12-07 01:56:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2034449 lines=4508
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4496 |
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
| `chromeBrowserPssKb` | {'int': 4496} |
| `chromeGpuPssKb` | {'int': 4496} |
| `chromeOtherPssKb` | {'int': 4496} |
| `chromeProcesses` | {'int': 4496} |
| `chromeProfiles` | {'int': 4496} |
| `chromeRendererMaxPssKb` | {'int': 4496} |
| `chromeRendererPssKb` | {'int': 4496} |
| `chromeRenderers` | {'int': 4496} |
| `chromeTabs` | {'int': 4496} |
| `chromeTabsProbedProfiles` | {'int': 4496} |
| `chromeUtilityPssKb` | {'int': 4496} |
| `desktopPssKb` | {'int': 4496} |
| `hostPssKb` | {'int': 4496} |
| `kind` | {'str': 4496} |
| `memAvailableKb` | {'int': 4496} |
| `memTotalKb` | {'int': 4496} |
| `otherPssKb` | {'int': 4496} |
| `processes` | {'int': 4496} |
| `pssFallbackProcesses` | {'int': 4496} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
