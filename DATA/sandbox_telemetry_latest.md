# sandbox_telemetry_parse — 2026-12-08 14:21:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2788243 lines=6173
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6161 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6161} |
| `chromeGpuPssKb` | {'int': 6161} |
| `chromeOtherPssKb` | {'int': 6161} |
| `chromeProcesses` | {'int': 6161} |
| `chromeProfiles` | {'int': 6161} |
| `chromeRendererMaxPssKb` | {'int': 6161} |
| `chromeRendererPssKb` | {'int': 6161} |
| `chromeRenderers` | {'int': 6161} |
| `chromeTabs` | {'int': 6161} |
| `chromeTabsProbedProfiles` | {'int': 6161} |
| `chromeUtilityPssKb` | {'int': 6161} |
| `desktopPssKb` | {'int': 6161} |
| `hostPssKb` | {'int': 6161} |
| `kind` | {'str': 6161} |
| `memAvailableKb` | {'int': 6161} |
| `memTotalKb` | {'int': 6161} |
| `otherPssKb` | {'int': 6161} |
| `processes` | {'int': 6161} |
| `pssFallbackProcesses` | {'int': 6161} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
