# sandbox_telemetry_parse — 2026-12-10 07:12:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3599740 lines=7970
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7954 |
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
| `chromeBrowserPssKb` | {'int': 7954} |
| `chromeGpuPssKb` | {'int': 7954} |
| `chromeOtherPssKb` | {'int': 7954} |
| `chromeProcesses` | {'int': 7954} |
| `chromeProfiles` | {'int': 7954} |
| `chromeRendererMaxPssKb` | {'int': 7954} |
| `chromeRendererPssKb` | {'int': 7954} |
| `chromeRenderers` | {'int': 7954} |
| `chromeTabs` | {'int': 7954} |
| `chromeTabsProbedProfiles` | {'int': 7954} |
| `chromeUtilityPssKb` | {'int': 7954} |
| `desktopPssKb` | {'int': 7954} |
| `hostPssKb` | {'int': 7954} |
| `kind` | {'str': 7954} |
| `memAvailableKb` | {'int': 7954} |
| `memTotalKb` | {'int': 7954} |
| `otherPssKb` | {'int': 7954} |
| `processes` | {'int': 7954} |
| `pssFallbackProcesses` | {'int': 7954} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
