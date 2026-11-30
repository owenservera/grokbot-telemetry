# sandbox_telemetry_parse — 2026-11-30 09:02:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1788805 lines=3960
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3952 |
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
| `chromeBrowserPssKb` | {'int': 3952} |
| `chromeGpuPssKb` | {'int': 3952} |
| `chromeOtherPssKb` | {'int': 3952} |
| `chromeProcesses` | {'int': 3952} |
| `chromeProfiles` | {'int': 3952} |
| `chromeRendererMaxPssKb` | {'int': 3952} |
| `chromeRendererPssKb` | {'int': 3952} |
| `chromeRenderers` | {'int': 3952} |
| `chromeTabs` | {'int': 3952} |
| `chromeTabsProbedProfiles` | {'int': 3952} |
| `chromeUtilityPssKb` | {'int': 3952} |
| `desktopPssKb` | {'int': 3952} |
| `hostPssKb` | {'int': 3952} |
| `kind` | {'str': 3952} |
| `memAvailableKb` | {'int': 3952} |
| `memTotalKb` | {'int': 3952} |
| `otherPssKb` | {'int': 3952} |
| `processes` | {'int': 3952} |
| `pssFallbackProcesses` | {'int': 3952} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
