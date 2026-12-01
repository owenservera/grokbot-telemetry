# sandbox_telemetry_parse — 2026-12-01 22:26:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2494542 lines=5522
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5512 |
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
| `chromeBrowserPssKb` | {'int': 5512} |
| `chromeGpuPssKb` | {'int': 5512} |
| `chromeOtherPssKb` | {'int': 5512} |
| `chromeProcesses` | {'int': 5512} |
| `chromeProfiles` | {'int': 5512} |
| `chromeRendererMaxPssKb` | {'int': 5512} |
| `chromeRendererPssKb` | {'int': 5512} |
| `chromeRenderers` | {'int': 5512} |
| `chromeTabs` | {'int': 5512} |
| `chromeTabsProbedProfiles` | {'int': 5512} |
| `chromeUtilityPssKb` | {'int': 5512} |
| `desktopPssKb` | {'int': 5512} |
| `hostPssKb` | {'int': 5512} |
| `kind` | {'str': 5512} |
| `memAvailableKb` | {'int': 5512} |
| `memTotalKb` | {'int': 5512} |
| `otherPssKb` | {'int': 5512} |
| `processes` | {'int': 5512} |
| `pssFallbackProcesses` | {'int': 5512} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
