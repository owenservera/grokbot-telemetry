# sandbox_telemetry_parse — 2026-12-10 04:49:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3548602 lines=7857
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7841 |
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
| `chromeBrowserPssKb` | {'int': 7841} |
| `chromeGpuPssKb` | {'int': 7841} |
| `chromeOtherPssKb` | {'int': 7841} |
| `chromeProcesses` | {'int': 7841} |
| `chromeProfiles` | {'int': 7841} |
| `chromeRendererMaxPssKb` | {'int': 7841} |
| `chromeRendererPssKb` | {'int': 7841} |
| `chromeRenderers` | {'int': 7841} |
| `chromeTabs` | {'int': 7841} |
| `chromeTabsProbedProfiles` | {'int': 7841} |
| `chromeUtilityPssKb` | {'int': 7841} |
| `desktopPssKb` | {'int': 7841} |
| `hostPssKb` | {'int': 7841} |
| `kind` | {'str': 7841} |
| `memAvailableKb` | {'int': 7841} |
| `memTotalKb` | {'int': 7841} |
| `otherPssKb` | {'int': 7841} |
| `processes` | {'int': 7841} |
| `pssFallbackProcesses` | {'int': 7841} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
