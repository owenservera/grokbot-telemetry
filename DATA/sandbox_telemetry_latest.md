# sandbox_telemetry_parse — 2026-12-02 23:10:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=163642 lines=370
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 360 |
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
| `chromeBrowserPssKb` | {'int': 360} |
| `chromeGpuPssKb` | {'int': 360} |
| `chromeOtherPssKb` | {'int': 360} |
| `chromeProcesses` | {'int': 360} |
| `chromeProfiles` | {'int': 360} |
| `chromeRendererMaxPssKb` | {'int': 360} |
| `chromeRendererPssKb` | {'int': 360} |
| `chromeRenderers` | {'int': 360} |
| `chromeTabs` | {'int': 360} |
| `chromeTabsProbedProfiles` | {'int': 360} |
| `chromeUtilityPssKb` | {'int': 360} |
| `desktopPssKb` | {'int': 360} |
| `hostPssKb` | {'int': 360} |
| `kind` | {'str': 360} |
| `memAvailableKb` | {'int': 360} |
| `memTotalKb` | {'int': 360} |
| `otherPssKb` | {'int': 360} |
| `processes` | {'int': 360} |
| `pssFallbackProcesses` | {'int': 360} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
