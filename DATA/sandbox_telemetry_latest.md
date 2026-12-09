# sandbox_telemetry_parse — 2026-12-10 00:53:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3463135 lines=7668
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7652 |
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
| `chromeBrowserPssKb` | {'int': 7652} |
| `chromeGpuPssKb` | {'int': 7652} |
| `chromeOtherPssKb` | {'int': 7652} |
| `chromeProcesses` | {'int': 7652} |
| `chromeProfiles` | {'int': 7652} |
| `chromeRendererMaxPssKb` | {'int': 7652} |
| `chromeRendererPssKb` | {'int': 7652} |
| `chromeRenderers` | {'int': 7652} |
| `chromeTabs` | {'int': 7652} |
| `chromeTabsProbedProfiles` | {'int': 7652} |
| `chromeUtilityPssKb` | {'int': 7652} |
| `desktopPssKb` | {'int': 7652} |
| `hostPssKb` | {'int': 7652} |
| `kind` | {'str': 7652} |
| `memAvailableKb` | {'int': 7652} |
| `memTotalKb` | {'int': 7652} |
| `otherPssKb` | {'int': 7652} |
| `processes` | {'int': 7652} |
| `pssFallbackProcesses` | {'int': 7652} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
