# sandbox_telemetry_parse — 2026-12-06 06:02:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1646222 lines=3650
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3638 |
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
| `chromeBrowserPssKb` | {'int': 3638} |
| `chromeGpuPssKb` | {'int': 3638} |
| `chromeOtherPssKb` | {'int': 3638} |
| `chromeProcesses` | {'int': 3638} |
| `chromeProfiles` | {'int': 3638} |
| `chromeRendererMaxPssKb` | {'int': 3638} |
| `chromeRendererPssKb` | {'int': 3638} |
| `chromeRenderers` | {'int': 3638} |
| `chromeTabs` | {'int': 3638} |
| `chromeTabsProbedProfiles` | {'int': 3638} |
| `chromeUtilityPssKb` | {'int': 3638} |
| `desktopPssKb` | {'int': 3638} |
| `hostPssKb` | {'int': 3638} |
| `kind` | {'str': 3638} |
| `memAvailableKb` | {'int': 3638} |
| `memTotalKb` | {'int': 3638} |
| `otherPssKb` | {'int': 3638} |
| `processes` | {'int': 3638} |
| `pssFallbackProcesses` | {'int': 3638} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
