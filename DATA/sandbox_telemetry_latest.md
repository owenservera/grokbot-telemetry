# sandbox_telemetry_parse — 2026-12-04 18:11:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=997770 lines=2216
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2204 |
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
| `chromeBrowserPssKb` | {'int': 2204} |
| `chromeGpuPssKb` | {'int': 2204} |
| `chromeOtherPssKb` | {'int': 2204} |
| `chromeProcesses` | {'int': 2204} |
| `chromeProfiles` | {'int': 2204} |
| `chromeRendererMaxPssKb` | {'int': 2204} |
| `chromeRendererPssKb` | {'int': 2204} |
| `chromeRenderers` | {'int': 2204} |
| `chromeTabs` | {'int': 2204} |
| `chromeTabsProbedProfiles` | {'int': 2204} |
| `chromeUtilityPssKb` | {'int': 2204} |
| `desktopPssKb` | {'int': 2204} |
| `hostPssKb` | {'int': 2204} |
| `kind` | {'str': 2204} |
| `memAvailableKb` | {'int': 2204} |
| `memTotalKb` | {'int': 2204} |
| `otherPssKb` | {'int': 2204} |
| `processes` | {'int': 2204} |
| `pssFallbackProcesses` | {'int': 2204} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
