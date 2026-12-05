# sandbox_telemetry_parse — 2026-12-05 08:58:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1260924 lines=2798
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2786 |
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
| `chromeBrowserPssKb` | {'int': 2786} |
| `chromeGpuPssKb` | {'int': 2786} |
| `chromeOtherPssKb` | {'int': 2786} |
| `chromeProcesses` | {'int': 2786} |
| `chromeProfiles` | {'int': 2786} |
| `chromeRendererMaxPssKb` | {'int': 2786} |
| `chromeRendererPssKb` | {'int': 2786} |
| `chromeRenderers` | {'int': 2786} |
| `chromeTabs` | {'int': 2786} |
| `chromeTabsProbedProfiles` | {'int': 2786} |
| `chromeUtilityPssKb` | {'int': 2786} |
| `desktopPssKb` | {'int': 2786} |
| `hostPssKb` | {'int': 2786} |
| `kind` | {'str': 2786} |
| `memAvailableKb` | {'int': 2786} |
| `memTotalKb` | {'int': 2786} |
| `otherPssKb` | {'int': 2786} |
| `processes` | {'int': 2786} |
| `pssFallbackProcesses` | {'int': 2786} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
