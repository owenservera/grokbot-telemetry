# sandbox_telemetry_parse — 2026-12-05 20:05:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1457646 lines=3233
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3221 |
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
| `chromeBrowserPssKb` | {'int': 3221} |
| `chromeGpuPssKb` | {'int': 3221} |
| `chromeOtherPssKb` | {'int': 3221} |
| `chromeProcesses` | {'int': 3221} |
| `chromeProfiles` | {'int': 3221} |
| `chromeRendererMaxPssKb` | {'int': 3221} |
| `chromeRendererPssKb` | {'int': 3221} |
| `chromeRenderers` | {'int': 3221} |
| `chromeTabs` | {'int': 3221} |
| `chromeTabsProbedProfiles` | {'int': 3221} |
| `chromeUtilityPssKb` | {'int': 3221} |
| `desktopPssKb` | {'int': 3221} |
| `hostPssKb` | {'int': 3221} |
| `kind` | {'str': 3221} |
| `memAvailableKb` | {'int': 3221} |
| `memTotalKb` | {'int': 3221} |
| `otherPssKb` | {'int': 3221} |
| `processes` | {'int': 3221} |
| `pssFallbackProcesses` | {'int': 3221} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
