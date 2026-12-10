# sandbox_telemetry_parse — 2026-12-10 02:44:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3500215 lines=7750
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7734 |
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
| `chromeBrowserPssKb` | {'int': 7734} |
| `chromeGpuPssKb` | {'int': 7734} |
| `chromeOtherPssKb` | {'int': 7734} |
| `chromeProcesses` | {'int': 7734} |
| `chromeProfiles` | {'int': 7734} |
| `chromeRendererMaxPssKb` | {'int': 7734} |
| `chromeRendererPssKb` | {'int': 7734} |
| `chromeRenderers` | {'int': 7734} |
| `chromeTabs` | {'int': 7734} |
| `chromeTabsProbedProfiles` | {'int': 7734} |
| `chromeUtilityPssKb` | {'int': 7734} |
| `desktopPssKb` | {'int': 7734} |
| `hostPssKb` | {'int': 7734} |
| `kind` | {'str': 7734} |
| `memAvailableKb` | {'int': 7734} |
| `memTotalKb` | {'int': 7734} |
| `otherPssKb` | {'int': 7734} |
| `processes` | {'int': 7734} |
| `pssFallbackProcesses` | {'int': 7734} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
