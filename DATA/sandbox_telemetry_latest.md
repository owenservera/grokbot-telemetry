# sandbox_telemetry_parse — 2026-12-10 06:38:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3587964 lines=7944
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7928 |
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
| `chromeBrowserPssKb` | {'int': 7928} |
| `chromeGpuPssKb` | {'int': 7928} |
| `chromeOtherPssKb` | {'int': 7928} |
| `chromeProcesses` | {'int': 7928} |
| `chromeProfiles` | {'int': 7928} |
| `chromeRendererMaxPssKb` | {'int': 7928} |
| `chromeRendererPssKb` | {'int': 7928} |
| `chromeRenderers` | {'int': 7928} |
| `chromeTabs` | {'int': 7928} |
| `chromeTabsProbedProfiles` | {'int': 7928} |
| `chromeUtilityPssKb` | {'int': 7928} |
| `desktopPssKb` | {'int': 7928} |
| `hostPssKb` | {'int': 7928} |
| `kind` | {'str': 7928} |
| `memAvailableKb` | {'int': 7928} |
| `memTotalKb` | {'int': 7928} |
| `otherPssKb` | {'int': 7928} |
| `processes` | {'int': 7928} |
| `pssFallbackProcesses` | {'int': 7928} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
