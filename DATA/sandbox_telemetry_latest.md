# sandbox_telemetry_parse — 2026-11-30 03:26:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1682512 lines=3725
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3717 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3717} |
| `chromeGpuPssKb` | {'int': 3717} |
| `chromeOtherPssKb` | {'int': 3717} |
| `chromeProcesses` | {'int': 3717} |
| `chromeProfiles` | {'int': 3717} |
| `chromeRendererMaxPssKb` | {'int': 3717} |
| `chromeRendererPssKb` | {'int': 3717} |
| `chromeRenderers` | {'int': 3717} |
| `chromeTabs` | {'int': 3717} |
| `chromeTabsProbedProfiles` | {'int': 3717} |
| `chromeUtilityPssKb` | {'int': 3717} |
| `desktopPssKb` | {'int': 3717} |
| `hostPssKb` | {'int': 3717} |
| `kind` | {'str': 3717} |
| `memAvailableKb` | {'int': 3717} |
| `memTotalKb` | {'int': 3717} |
| `otherPssKb` | {'int': 3717} |
| `processes` | {'int': 3717} |
| `pssFallbackProcesses` | {'int': 3717} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
