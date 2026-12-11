# sandbox_telemetry_parse — 2026-12-11 01:27:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3970819 lines=8791
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8773 |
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
| `chromeBrowserPssKb` | {'int': 8773} |
| `chromeGpuPssKb` | {'int': 8773} |
| `chromeOtherPssKb` | {'int': 8773} |
| `chromeProcesses` | {'int': 8773} |
| `chromeProfiles` | {'int': 8773} |
| `chromeRendererMaxPssKb` | {'int': 8773} |
| `chromeRendererPssKb` | {'int': 8773} |
| `chromeRenderers` | {'int': 8773} |
| `chromeTabs` | {'int': 8773} |
| `chromeTabsProbedProfiles` | {'int': 8773} |
| `chromeUtilityPssKb` | {'int': 8773} |
| `desktopPssKb` | {'int': 8773} |
| `hostPssKb` | {'int': 8773} |
| `kind` | {'str': 8773} |
| `memAvailableKb` | {'int': 8773} |
| `memTotalKb` | {'int': 8773} |
| `otherPssKb` | {'int': 8773} |
| `processes` | {'int': 8773} |
| `pssFallbackProcesses` | {'int': 8773} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
