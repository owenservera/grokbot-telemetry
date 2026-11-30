# sandbox_telemetry_parse — 2026-11-30 22:35:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2054843 lines=4548
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4540 |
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
| `chromeBrowserPssKb` | {'int': 4540} |
| `chromeGpuPssKb` | {'int': 4540} |
| `chromeOtherPssKb` | {'int': 4540} |
| `chromeProcesses` | {'int': 4540} |
| `chromeProfiles` | {'int': 4540} |
| `chromeRendererMaxPssKb` | {'int': 4540} |
| `chromeRendererPssKb` | {'int': 4540} |
| `chromeRenderers` | {'int': 4540} |
| `chromeTabs` | {'int': 4540} |
| `chromeTabsProbedProfiles` | {'int': 4540} |
| `chromeUtilityPssKb` | {'int': 4540} |
| `desktopPssKb` | {'int': 4540} |
| `hostPssKb` | {'int': 4540} |
| `kind` | {'str': 4540} |
| `memAvailableKb` | {'int': 4540} |
| `memTotalKb` | {'int': 4540} |
| `otherPssKb` | {'int': 4540} |
| `processes` | {'int': 4540} |
| `pssFallbackProcesses` | {'int': 4540} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
