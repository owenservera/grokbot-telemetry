# sandbox_telemetry_parse — 2026-12-01 14:03:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2343329 lines=5186
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5178 |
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
| `chromeBrowserPssKb` | {'int': 5178} |
| `chromeGpuPssKb` | {'int': 5178} |
| `chromeOtherPssKb` | {'int': 5178} |
| `chromeProcesses` | {'int': 5178} |
| `chromeProfiles` | {'int': 5178} |
| `chromeRendererMaxPssKb` | {'int': 5178} |
| `chromeRendererPssKb` | {'int': 5178} |
| `chromeRenderers` | {'int': 5178} |
| `chromeTabs` | {'int': 5178} |
| `chromeTabsProbedProfiles` | {'int': 5178} |
| `chromeUtilityPssKb` | {'int': 5178} |
| `desktopPssKb` | {'int': 5178} |
| `hostPssKb` | {'int': 5178} |
| `kind` | {'str': 5178} |
| `memAvailableKb` | {'int': 5178} |
| `memTotalKb` | {'int': 5178} |
| `otherPssKb` | {'int': 5178} |
| `processes` | {'int': 5178} |
| `pssFallbackProcesses` | {'int': 5178} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
