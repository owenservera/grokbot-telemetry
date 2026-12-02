# sandbox_telemetry_parse — 2026-12-02 22:32:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=150518 lines=341
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 331 |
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
| `chromeBrowserPssKb` | {'int': 331} |
| `chromeGpuPssKb` | {'int': 331} |
| `chromeOtherPssKb` | {'int': 331} |
| `chromeProcesses` | {'int': 331} |
| `chromeProfiles` | {'int': 331} |
| `chromeRendererMaxPssKb` | {'int': 331} |
| `chromeRendererPssKb` | {'int': 331} |
| `chromeRenderers` | {'int': 331} |
| `chromeTabs` | {'int': 331} |
| `chromeTabsProbedProfiles` | {'int': 331} |
| `chromeUtilityPssKb` | {'int': 331} |
| `desktopPssKb` | {'int': 331} |
| `hostPssKb` | {'int': 331} |
| `kind` | {'str': 331} |
| `memAvailableKb` | {'int': 331} |
| `memTotalKb` | {'int': 331} |
| `otherPssKb` | {'int': 331} |
| `processes` | {'int': 331} |
| `pssFallbackProcesses` | {'int': 331} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
