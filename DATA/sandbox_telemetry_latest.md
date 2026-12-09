# sandbox_telemetry_parse — 2026-12-09 19:39:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3364935 lines=7451
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7435 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7435} |
| `chromeGpuPssKb` | {'int': 7435} |
| `chromeOtherPssKb` | {'int': 7435} |
| `chromeProcesses` | {'int': 7435} |
| `chromeProfiles` | {'int': 7435} |
| `chromeRendererMaxPssKb` | {'int': 7435} |
| `chromeRendererPssKb` | {'int': 7435} |
| `chromeRenderers` | {'int': 7435} |
| `chromeTabs` | {'int': 7435} |
| `chromeTabsProbedProfiles` | {'int': 7435} |
| `chromeUtilityPssKb` | {'int': 7435} |
| `desktopPssKb` | {'int': 7435} |
| `hostPssKb` | {'int': 7435} |
| `kind` | {'str': 7435} |
| `memAvailableKb` | {'int': 7435} |
| `memTotalKb` | {'int': 7435} |
| `otherPssKb` | {'int': 7435} |
| `processes` | {'int': 7435} |
| `pssFallbackProcesses` | {'int': 7435} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
