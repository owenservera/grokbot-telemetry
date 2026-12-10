# sandbox_telemetry_parse — 2026-12-11 00:18:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3948625 lines=8742
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8724 |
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
| `chromeBrowserPssKb` | {'int': 8724} |
| `chromeGpuPssKb` | {'int': 8724} |
| `chromeOtherPssKb` | {'int': 8724} |
| `chromeProcesses` | {'int': 8724} |
| `chromeProfiles` | {'int': 8724} |
| `chromeRendererMaxPssKb` | {'int': 8724} |
| `chromeRendererPssKb` | {'int': 8724} |
| `chromeRenderers` | {'int': 8724} |
| `chromeTabs` | {'int': 8724} |
| `chromeTabsProbedProfiles` | {'int': 8724} |
| `chromeUtilityPssKb` | {'int': 8724} |
| `desktopPssKb` | {'int': 8724} |
| `hostPssKb` | {'int': 8724} |
| `kind` | {'str': 8724} |
| `memAvailableKb` | {'int': 8724} |
| `memTotalKb` | {'int': 8724} |
| `otherPssKb` | {'int': 8724} |
| `processes` | {'int': 8724} |
| `pssFallbackProcesses` | {'int': 8724} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
