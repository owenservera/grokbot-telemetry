# sandbox_telemetry_parse — 2026-12-02 14:25:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2804744 lines=6208
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6198 |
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
| `chromeBrowserPssKb` | {'int': 6198} |
| `chromeGpuPssKb` | {'int': 6198} |
| `chromeOtherPssKb` | {'int': 6198} |
| `chromeProcesses` | {'int': 6198} |
| `chromeProfiles` | {'int': 6198} |
| `chromeRendererMaxPssKb` | {'int': 6198} |
| `chromeRendererPssKb` | {'int': 6198} |
| `chromeRenderers` | {'int': 6198} |
| `chromeTabs` | {'int': 6198} |
| `chromeTabsProbedProfiles` | {'int': 6198} |
| `chromeUtilityPssKb` | {'int': 6198} |
| `desktopPssKb` | {'int': 6198} |
| `hostPssKb` | {'int': 6198} |
| `kind` | {'str': 6198} |
| `memAvailableKb` | {'int': 6198} |
| `memTotalKb` | {'int': 6198} |
| `otherPssKb` | {'int': 6198} |
| `processes` | {'int': 6198} |
| `pssFallbackProcesses` | {'int': 6198} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
