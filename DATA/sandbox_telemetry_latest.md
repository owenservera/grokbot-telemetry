# sandbox_telemetry_parse — 2026-12-07 00:11:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2002307 lines=4437
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4425 |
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
| `chromeBrowserPssKb` | {'int': 4425} |
| `chromeGpuPssKb` | {'int': 4425} |
| `chromeOtherPssKb` | {'int': 4425} |
| `chromeProcesses` | {'int': 4425} |
| `chromeProfiles` | {'int': 4425} |
| `chromeRendererMaxPssKb` | {'int': 4425} |
| `chromeRendererPssKb` | {'int': 4425} |
| `chromeRenderers` | {'int': 4425} |
| `chromeTabs` | {'int': 4425} |
| `chromeTabsProbedProfiles` | {'int': 4425} |
| `chromeUtilityPssKb` | {'int': 4425} |
| `desktopPssKb` | {'int': 4425} |
| `hostPssKb` | {'int': 4425} |
| `kind` | {'str': 4425} |
| `memAvailableKb` | {'int': 4425} |
| `memTotalKb` | {'int': 4425} |
| `otherPssKb` | {'int': 4425} |
| `processes` | {'int': 4425} |
| `pssFallbackProcesses` | {'int': 4425} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
