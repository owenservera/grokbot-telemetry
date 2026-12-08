# sandbox_telemetry_parse — 2026-12-08 08:29:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2671540 lines=5915
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5903 |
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
| `chromeBrowserPssKb` | {'int': 5903} |
| `chromeGpuPssKb` | {'int': 5903} |
| `chromeOtherPssKb` | {'int': 5903} |
| `chromeProcesses` | {'int': 5903} |
| `chromeProfiles` | {'int': 5903} |
| `chromeRendererMaxPssKb` | {'int': 5903} |
| `chromeRendererPssKb` | {'int': 5903} |
| `chromeRenderers` | {'int': 5903} |
| `chromeTabs` | {'int': 5903} |
| `chromeTabsProbedProfiles` | {'int': 5903} |
| `chromeUtilityPssKb` | {'int': 5903} |
| `desktopPssKb` | {'int': 5903} |
| `hostPssKb` | {'int': 5903} |
| `kind` | {'str': 5903} |
| `memAvailableKb` | {'int': 5903} |
| `memTotalKb` | {'int': 5903} |
| `otherPssKb` | {'int': 5903} |
| `processes` | {'int': 5903} |
| `pssFallbackProcesses` | {'int': 5903} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
