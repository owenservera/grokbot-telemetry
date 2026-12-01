# sandbox_telemetry_parse — 2026-12-01 01:37:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2110907 lines=4672
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4664 |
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
| `chromeBrowserPssKb` | {'int': 4664} |
| `chromeGpuPssKb` | {'int': 4664} |
| `chromeOtherPssKb` | {'int': 4664} |
| `chromeProcesses` | {'int': 4664} |
| `chromeProfiles` | {'int': 4664} |
| `chromeRendererMaxPssKb` | {'int': 4664} |
| `chromeRendererPssKb` | {'int': 4664} |
| `chromeRenderers` | {'int': 4664} |
| `chromeTabs` | {'int': 4664} |
| `chromeTabsProbedProfiles` | {'int': 4664} |
| `chromeUtilityPssKb` | {'int': 4664} |
| `desktopPssKb` | {'int': 4664} |
| `hostPssKb` | {'int': 4664} |
| `kind` | {'str': 4664} |
| `memAvailableKb` | {'int': 4664} |
| `memTotalKb` | {'int': 4664} |
| `otherPssKb` | {'int': 4664} |
| `processes` | {'int': 4664} |
| `pssFallbackProcesses` | {'int': 4664} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
