# sandbox_telemetry_parse — 2026-12-01 17:13:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2403206 lines=5320
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5310 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5310} |
| `chromeGpuPssKb` | {'int': 5310} |
| `chromeOtherPssKb` | {'int': 5310} |
| `chromeProcesses` | {'int': 5310} |
| `chromeProfiles` | {'int': 5310} |
| `chromeRendererMaxPssKb` | {'int': 5310} |
| `chromeRendererPssKb` | {'int': 5310} |
| `chromeRenderers` | {'int': 5310} |
| `chromeTabs` | {'int': 5310} |
| `chromeTabsProbedProfiles` | {'int': 5310} |
| `chromeUtilityPssKb` | {'int': 5310} |
| `desktopPssKb` | {'int': 5310} |
| `hostPssKb` | {'int': 5310} |
| `kind` | {'str': 5310} |
| `memAvailableKb` | {'int': 5310} |
| `memTotalKb` | {'int': 5310} |
| `otherPssKb` | {'int': 5310} |
| `processes` | {'int': 5310} |
| `pssFallbackProcesses` | {'int': 5310} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
