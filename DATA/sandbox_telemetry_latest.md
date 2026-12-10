# sandbox_telemetry_parse — 2026-12-10 08:03:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3617403 lines=8009
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7993 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7993} |
| `chromeGpuPssKb` | {'int': 7993} |
| `chromeOtherPssKb` | {'int': 7993} |
| `chromeProcesses` | {'int': 7993} |
| `chromeProfiles` | {'int': 7993} |
| `chromeRendererMaxPssKb` | {'int': 7993} |
| `chromeRendererPssKb` | {'int': 7993} |
| `chromeRenderers` | {'int': 7993} |
| `chromeTabs` | {'int': 7993} |
| `chromeTabsProbedProfiles` | {'int': 7993} |
| `chromeUtilityPssKb` | {'int': 7993} |
| `desktopPssKb` | {'int': 7993} |
| `hostPssKb` | {'int': 7993} |
| `kind` | {'str': 7993} |
| `memAvailableKb` | {'int': 7993} |
| `memTotalKb` | {'int': 7993} |
| `otherPssKb` | {'int': 7993} |
| `processes` | {'int': 7993} |
| `pssFallbackProcesses` | {'int': 7993} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
