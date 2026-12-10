# sandbox_telemetry_parse — 2026-12-10 01:06:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3468559 lines=7680
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7664 |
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
| `chromeBrowserPssKb` | {'int': 7664} |
| `chromeGpuPssKb` | {'int': 7664} |
| `chromeOtherPssKb` | {'int': 7664} |
| `chromeProcesses` | {'int': 7664} |
| `chromeProfiles` | {'int': 7664} |
| `chromeRendererMaxPssKb` | {'int': 7664} |
| `chromeRendererPssKb` | {'int': 7664} |
| `chromeRenderers` | {'int': 7664} |
| `chromeTabs` | {'int': 7664} |
| `chromeTabsProbedProfiles` | {'int': 7664} |
| `chromeUtilityPssKb` | {'int': 7664} |
| `desktopPssKb` | {'int': 7664} |
| `hostPssKb` | {'int': 7664} |
| `kind` | {'str': 7664} |
| `memAvailableKb` | {'int': 7664} |
| `memTotalKb` | {'int': 7664} |
| `otherPssKb` | {'int': 7664} |
| `processes` | {'int': 7664} |
| `pssFallbackProcesses` | {'int': 7664} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
