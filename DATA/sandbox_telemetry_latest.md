# sandbox_telemetry_parse — 2026-11-30 06:12:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1734965 lines=3841
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3833 |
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
| `chromeBrowserPssKb` | {'int': 3833} |
| `chromeGpuPssKb` | {'int': 3833} |
| `chromeOtherPssKb` | {'int': 3833} |
| `chromeProcesses` | {'int': 3833} |
| `chromeProfiles` | {'int': 3833} |
| `chromeRendererMaxPssKb` | {'int': 3833} |
| `chromeRendererPssKb` | {'int': 3833} |
| `chromeRenderers` | {'int': 3833} |
| `chromeTabs` | {'int': 3833} |
| `chromeTabsProbedProfiles` | {'int': 3833} |
| `chromeUtilityPssKb` | {'int': 3833} |
| `desktopPssKb` | {'int': 3833} |
| `hostPssKb` | {'int': 3833} |
| `kind` | {'str': 3833} |
| `memAvailableKb` | {'int': 3833} |
| `memTotalKb` | {'int': 3833} |
| `otherPssKb` | {'int': 3833} |
| `processes` | {'int': 3833} |
| `pssFallbackProcesses` | {'int': 3833} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
