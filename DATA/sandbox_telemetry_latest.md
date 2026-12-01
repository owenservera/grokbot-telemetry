# sandbox_telemetry_parse — 2026-12-01 21:53:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2484146 lines=5499
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5489 |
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
| `chromeBrowserPssKb` | {'int': 5489} |
| `chromeGpuPssKb` | {'int': 5489} |
| `chromeOtherPssKb` | {'int': 5489} |
| `chromeProcesses` | {'int': 5489} |
| `chromeProfiles` | {'int': 5489} |
| `chromeRendererMaxPssKb` | {'int': 5489} |
| `chromeRendererPssKb` | {'int': 5489} |
| `chromeRenderers` | {'int': 5489} |
| `chromeTabs` | {'int': 5489} |
| `chromeTabsProbedProfiles` | {'int': 5489} |
| `chromeUtilityPssKb` | {'int': 5489} |
| `desktopPssKb` | {'int': 5489} |
| `hostPssKb` | {'int': 5489} |
| `kind` | {'str': 5489} |
| `memAvailableKb` | {'int': 5489} |
| `memTotalKb` | {'int': 5489} |
| `otherPssKb` | {'int': 5489} |
| `processes` | {'int': 5489} |
| `pssFallbackProcesses` | {'int': 5489} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
