# sandbox_telemetry_parse — 2026-11-29 09:05:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1315508 lines=2914
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2906 |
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
| `chromeBrowserPssKb` | {'int': 2906} |
| `chromeGpuPssKb` | {'int': 2906} |
| `chromeOtherPssKb` | {'int': 2906} |
| `chromeProcesses` | {'int': 2906} |
| `chromeProfiles` | {'int': 2906} |
| `chromeRendererMaxPssKb` | {'int': 2906} |
| `chromeRendererPssKb` | {'int': 2906} |
| `chromeRenderers` | {'int': 2906} |
| `chromeTabs` | {'int': 2906} |
| `chromeTabsProbedProfiles` | {'int': 2906} |
| `chromeUtilityPssKb` | {'int': 2906} |
| `desktopPssKb` | {'int': 2906} |
| `hostPssKb` | {'int': 2906} |
| `kind` | {'str': 2906} |
| `memAvailableKb` | {'int': 2906} |
| `memTotalKb` | {'int': 2906} |
| `otherPssKb` | {'int': 2906} |
| `processes` | {'int': 2906} |
| `pssFallbackProcesses` | {'int': 2906} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
