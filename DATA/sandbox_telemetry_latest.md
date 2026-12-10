# sandbox_telemetry_parse — 2026-12-10 22:22:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3909673 lines=8656
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8638 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8638} |
| `chromeGpuPssKb` | {'int': 8638} |
| `chromeOtherPssKb` | {'int': 8638} |
| `chromeProcesses` | {'int': 8638} |
| `chromeProfiles` | {'int': 8638} |
| `chromeRendererMaxPssKb` | {'int': 8638} |
| `chromeRendererPssKb` | {'int': 8638} |
| `chromeRenderers` | {'int': 8638} |
| `chromeTabs` | {'int': 8638} |
| `chromeTabsProbedProfiles` | {'int': 8638} |
| `chromeUtilityPssKb` | {'int': 8638} |
| `desktopPssKb` | {'int': 8638} |
| `hostPssKb` | {'int': 8638} |
| `kind` | {'str': 8638} |
| `memAvailableKb` | {'int': 8638} |
| `memTotalKb` | {'int': 8638} |
| `otherPssKb` | {'int': 8638} |
| `processes` | {'int': 8638} |
| `pssFallbackProcesses` | {'int': 8638} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
