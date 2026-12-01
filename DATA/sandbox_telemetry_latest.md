# sandbox_telemetry_parse — 2026-12-01 14:39:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2357356 lines=5217
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5209 |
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
| `chromeBrowserPssKb` | {'int': 5209} |
| `chromeGpuPssKb` | {'int': 5209} |
| `chromeOtherPssKb` | {'int': 5209} |
| `chromeProcesses` | {'int': 5209} |
| `chromeProfiles` | {'int': 5209} |
| `chromeRendererMaxPssKb` | {'int': 5209} |
| `chromeRendererPssKb` | {'int': 5209} |
| `chromeRenderers` | {'int': 5209} |
| `chromeTabs` | {'int': 5209} |
| `chromeTabsProbedProfiles` | {'int': 5209} |
| `chromeUtilityPssKb` | {'int': 5209} |
| `desktopPssKb` | {'int': 5209} |
| `hostPssKb` | {'int': 5209} |
| `kind` | {'str': 5209} |
| `memAvailableKb` | {'int': 5209} |
| `memTotalKb` | {'int': 5209} |
| `otherPssKb` | {'int': 5209} |
| `processes` | {'int': 5209} |
| `pssFallbackProcesses` | {'int': 5209} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
