# sandbox_telemetry_parse — 2026-12-11 01:42:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3975349 lines=8801
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8783 |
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
| `chromeBrowserPssKb` | {'int': 8783} |
| `chromeGpuPssKb` | {'int': 8783} |
| `chromeOtherPssKb` | {'int': 8783} |
| `chromeProcesses` | {'int': 8783} |
| `chromeProfiles` | {'int': 8783} |
| `chromeRendererMaxPssKb` | {'int': 8783} |
| `chromeRendererPssKb` | {'int': 8783} |
| `chromeRenderers` | {'int': 8783} |
| `chromeTabs` | {'int': 8783} |
| `chromeTabsProbedProfiles` | {'int': 8783} |
| `chromeUtilityPssKb` | {'int': 8783} |
| `desktopPssKb` | {'int': 8783} |
| `hostPssKb` | {'int': 8783} |
| `kind` | {'str': 8783} |
| `memAvailableKb` | {'int': 8783} |
| `memTotalKb` | {'int': 8783} |
| `otherPssKb` | {'int': 8783} |
| `processes` | {'int': 8783} |
| `pssFallbackProcesses` | {'int': 8783} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
