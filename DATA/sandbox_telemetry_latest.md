# sandbox_telemetry_parse — 2026-12-01 00:01:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2079253 lines=4602
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4594 |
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
| `chromeBrowserPssKb` | {'int': 4594} |
| `chromeGpuPssKb` | {'int': 4594} |
| `chromeOtherPssKb` | {'int': 4594} |
| `chromeProcesses` | {'int': 4594} |
| `chromeProfiles` | {'int': 4594} |
| `chromeRendererMaxPssKb` | {'int': 4594} |
| `chromeRendererPssKb` | {'int': 4594} |
| `chromeRenderers` | {'int': 4594} |
| `chromeTabs` | {'int': 4594} |
| `chromeTabsProbedProfiles` | {'int': 4594} |
| `chromeUtilityPssKb` | {'int': 4594} |
| `desktopPssKb` | {'int': 4594} |
| `hostPssKb` | {'int': 4594} |
| `kind` | {'str': 4594} |
| `memAvailableKb` | {'int': 4594} |
| `memTotalKb` | {'int': 4594} |
| `otherPssKb` | {'int': 4594} |
| `processes` | {'int': 4594} |
| `pssFallbackProcesses` | {'int': 4594} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
