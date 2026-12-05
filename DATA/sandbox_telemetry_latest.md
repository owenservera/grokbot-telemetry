# sandbox_telemetry_parse — 2026-12-05 01:53:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1137034 lines=2524
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2512 |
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
| `chromeBrowserPssKb` | {'int': 2512} |
| `chromeGpuPssKb` | {'int': 2512} |
| `chromeOtherPssKb` | {'int': 2512} |
| `chromeProcesses` | {'int': 2512} |
| `chromeProfiles` | {'int': 2512} |
| `chromeRendererMaxPssKb` | {'int': 2512} |
| `chromeRendererPssKb` | {'int': 2512} |
| `chromeRenderers` | {'int': 2512} |
| `chromeTabs` | {'int': 2512} |
| `chromeTabsProbedProfiles` | {'int': 2512} |
| `chromeUtilityPssKb` | {'int': 2512} |
| `desktopPssKb` | {'int': 2512} |
| `hostPssKb` | {'int': 2512} |
| `kind` | {'str': 2512} |
| `memAvailableKb` | {'int': 2512} |
| `memTotalKb` | {'int': 2512} |
| `otherPssKb` | {'int': 2512} |
| `processes` | {'int': 2512} |
| `pssFallbackProcesses` | {'int': 2512} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
