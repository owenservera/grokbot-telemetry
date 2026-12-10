# sandbox_telemetry_parse — 2026-12-10 01:19:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3472629 lines=7689
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7673 |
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
| `chromeBrowserPssKb` | {'int': 7673} |
| `chromeGpuPssKb` | {'int': 7673} |
| `chromeOtherPssKb` | {'int': 7673} |
| `chromeProcesses` | {'int': 7673} |
| `chromeProfiles` | {'int': 7673} |
| `chromeRendererMaxPssKb` | {'int': 7673} |
| `chromeRendererPssKb` | {'int': 7673} |
| `chromeRenderers` | {'int': 7673} |
| `chromeTabs` | {'int': 7673} |
| `chromeTabsProbedProfiles` | {'int': 7673} |
| `chromeUtilityPssKb` | {'int': 7673} |
| `desktopPssKb` | {'int': 7673} |
| `hostPssKb` | {'int': 7673} |
| `kind` | {'str': 7673} |
| `memAvailableKb` | {'int': 7673} |
| `memTotalKb` | {'int': 7673} |
| `otherPssKb` | {'int': 7673} |
| `processes` | {'int': 7673} |
| `pssFallbackProcesses` | {'int': 7673} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
