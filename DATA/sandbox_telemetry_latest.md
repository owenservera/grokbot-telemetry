# sandbox_telemetry_parse — 2026-12-02 09:03:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2701644 lines=5980
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5970 |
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
| `chromeBrowserPssKb` | {'int': 5970} |
| `chromeGpuPssKb` | {'int': 5970} |
| `chromeOtherPssKb` | {'int': 5970} |
| `chromeProcesses` | {'int': 5970} |
| `chromeProfiles` | {'int': 5970} |
| `chromeRendererMaxPssKb` | {'int': 5970} |
| `chromeRendererPssKb` | {'int': 5970} |
| `chromeRenderers` | {'int': 5970} |
| `chromeTabs` | {'int': 5970} |
| `chromeTabsProbedProfiles` | {'int': 5970} |
| `chromeUtilityPssKb` | {'int': 5970} |
| `desktopPssKb` | {'int': 5970} |
| `hostPssKb` | {'int': 5970} |
| `kind` | {'str': 5970} |
| `memAvailableKb` | {'int': 5970} |
| `memTotalKb` | {'int': 5970} |
| `otherPssKb` | {'int': 5970} |
| `processes` | {'int': 5970} |
| `pssFallbackProcesses` | {'int': 5970} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
