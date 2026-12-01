# sandbox_telemetry_parse — 2026-12-01 17:07:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2400488 lines=5314
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5304 |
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
| `chromeBrowserPssKb` | {'int': 5304} |
| `chromeGpuPssKb` | {'int': 5304} |
| `chromeOtherPssKb` | {'int': 5304} |
| `chromeProcesses` | {'int': 5304} |
| `chromeProfiles` | {'int': 5304} |
| `chromeRendererMaxPssKb` | {'int': 5304} |
| `chromeRendererPssKb` | {'int': 5304} |
| `chromeRenderers` | {'int': 5304} |
| `chromeTabs` | {'int': 5304} |
| `chromeTabsProbedProfiles` | {'int': 5304} |
| `chromeUtilityPssKb` | {'int': 5304} |
| `desktopPssKb` | {'int': 5304} |
| `hostPssKb` | {'int': 5304} |
| `kind` | {'str': 5304} |
| `memAvailableKb` | {'int': 5304} |
| `memTotalKb` | {'int': 5304} |
| `otherPssKb` | {'int': 5304} |
| `processes` | {'int': 5304} |
| `pssFallbackProcesses` | {'int': 5304} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
