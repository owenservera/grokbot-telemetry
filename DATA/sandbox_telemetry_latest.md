# sandbox_telemetry_parse — 2026-12-10 22:05:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3902880 lines=8641
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8623 |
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
| `chromeBrowserPssKb` | {'int': 8623} |
| `chromeGpuPssKb` | {'int': 8623} |
| `chromeOtherPssKb` | {'int': 8623} |
| `chromeProcesses` | {'int': 8623} |
| `chromeProfiles` | {'int': 8623} |
| `chromeRendererMaxPssKb` | {'int': 8623} |
| `chromeRendererPssKb` | {'int': 8623} |
| `chromeRenderers` | {'int': 8623} |
| `chromeTabs` | {'int': 8623} |
| `chromeTabsProbedProfiles` | {'int': 8623} |
| `chromeUtilityPssKb` | {'int': 8623} |
| `desktopPssKb` | {'int': 8623} |
| `hostPssKb` | {'int': 8623} |
| `kind` | {'str': 8623} |
| `memAvailableKb` | {'int': 8623} |
| `memTotalKb` | {'int': 8623} |
| `otherPssKb` | {'int': 8623} |
| `processes` | {'int': 8623} |
| `pssFallbackProcesses` | {'int': 8623} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
