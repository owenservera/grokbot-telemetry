# sandbox_telemetry_parse — 2026-12-01 02:22:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2124928 lines=4703
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4695 |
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
| `chromeBrowserPssKb` | {'int': 4695} |
| `chromeGpuPssKb` | {'int': 4695} |
| `chromeOtherPssKb` | {'int': 4695} |
| `chromeProcesses` | {'int': 4695} |
| `chromeProfiles` | {'int': 4695} |
| `chromeRendererMaxPssKb` | {'int': 4695} |
| `chromeRendererPssKb` | {'int': 4695} |
| `chromeRenderers` | {'int': 4695} |
| `chromeTabs` | {'int': 4695} |
| `chromeTabsProbedProfiles` | {'int': 4695} |
| `chromeUtilityPssKb` | {'int': 4695} |
| `desktopPssKb` | {'int': 4695} |
| `hostPssKb` | {'int': 4695} |
| `kind` | {'str': 4695} |
| `memAvailableKb` | {'int': 4695} |
| `memTotalKb` | {'int': 4695} |
| `otherPssKb` | {'int': 4695} |
| `processes` | {'int': 4695} |
| `pssFallbackProcesses` | {'int': 4695} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
