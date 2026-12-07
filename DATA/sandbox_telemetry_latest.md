# sandbox_telemetry_parse — 2026-12-07 07:52:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2149914 lines=4763
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4751 |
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
| `chromeBrowserPssKb` | {'int': 4751} |
| `chromeGpuPssKb` | {'int': 4751} |
| `chromeOtherPssKb` | {'int': 4751} |
| `chromeProcesses` | {'int': 4751} |
| `chromeProfiles` | {'int': 4751} |
| `chromeRendererMaxPssKb` | {'int': 4751} |
| `chromeRendererPssKb` | {'int': 4751} |
| `chromeRenderers` | {'int': 4751} |
| `chromeTabs` | {'int': 4751} |
| `chromeTabsProbedProfiles` | {'int': 4751} |
| `chromeUtilityPssKb` | {'int': 4751} |
| `desktopPssKb` | {'int': 4751} |
| `hostPssKb` | {'int': 4751} |
| `kind` | {'str': 4751} |
| `memAvailableKb` | {'int': 4751} |
| `memTotalKb` | {'int': 4751} |
| `otherPssKb` | {'int': 4751} |
| `processes` | {'int': 4751} |
| `pssFallbackProcesses` | {'int': 4751} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
