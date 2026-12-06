# sandbox_telemetry_parse — 2026-12-06 18:42:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1890568 lines=4190
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4178 |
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
| `chromeBrowserPssKb` | {'int': 4178} |
| `chromeGpuPssKb` | {'int': 4178} |
| `chromeOtherPssKb` | {'int': 4178} |
| `chromeProcesses` | {'int': 4178} |
| `chromeProfiles` | {'int': 4178} |
| `chromeRendererMaxPssKb` | {'int': 4178} |
| `chromeRendererPssKb` | {'int': 4178} |
| `chromeRenderers` | {'int': 4178} |
| `chromeTabs` | {'int': 4178} |
| `chromeTabsProbedProfiles` | {'int': 4178} |
| `chromeUtilityPssKb` | {'int': 4178} |
| `desktopPssKb` | {'int': 4178} |
| `hostPssKb` | {'int': 4178} |
| `kind` | {'str': 4178} |
| `memAvailableKb` | {'int': 4178} |
| `memTotalKb` | {'int': 4178} |
| `otherPssKb` | {'int': 4178} |
| `processes` | {'int': 4178} |
| `pssFallbackProcesses` | {'int': 4178} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
