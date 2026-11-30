# sandbox_telemetry_parse — 2026-11-30 22:01:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2044438 lines=4525
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4517 |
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
| `chromeBrowserPssKb` | {'int': 4517} |
| `chromeGpuPssKb` | {'int': 4517} |
| `chromeOtherPssKb` | {'int': 4517} |
| `chromeProcesses` | {'int': 4517} |
| `chromeProfiles` | {'int': 4517} |
| `chromeRendererMaxPssKb` | {'int': 4517} |
| `chromeRendererPssKb` | {'int': 4517} |
| `chromeRenderers` | {'int': 4517} |
| `chromeTabs` | {'int': 4517} |
| `chromeTabsProbedProfiles` | {'int': 4517} |
| `chromeUtilityPssKb` | {'int': 4517} |
| `desktopPssKb` | {'int': 4517} |
| `hostPssKb` | {'int': 4517} |
| `kind` | {'str': 4517} |
| `memAvailableKb` | {'int': 4517} |
| `memTotalKb` | {'int': 4517} |
| `otherPssKb` | {'int': 4517} |
| `processes` | {'int': 4517} |
| `pssFallbackProcesses` | {'int': 4517} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
