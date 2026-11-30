# sandbox_telemetry_parse — 2026-11-30 17:19:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1958946 lines=4336
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4328 |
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
| `chromeBrowserPssKb` | {'int': 4328} |
| `chromeGpuPssKb` | {'int': 4328} |
| `chromeOtherPssKb` | {'int': 4328} |
| `chromeProcesses` | {'int': 4328} |
| `chromeProfiles` | {'int': 4328} |
| `chromeRendererMaxPssKb` | {'int': 4328} |
| `chromeRendererPssKb` | {'int': 4328} |
| `chromeRenderers` | {'int': 4328} |
| `chromeTabs` | {'int': 4328} |
| `chromeTabsProbedProfiles` | {'int': 4328} |
| `chromeUtilityPssKb` | {'int': 4328} |
| `desktopPssKb` | {'int': 4328} |
| `hostPssKb` | {'int': 4328} |
| `kind` | {'str': 4328} |
| `memAvailableKb` | {'int': 4328} |
| `memTotalKb` | {'int': 4328} |
| `otherPssKb` | {'int': 4328} |
| `processes` | {'int': 4328} |
| `pssFallbackProcesses` | {'int': 4328} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
