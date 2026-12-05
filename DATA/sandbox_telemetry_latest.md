# sandbox_telemetry_parse — 2026-12-06 00:37:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1545369 lines=3427
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3415 |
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
| `chromeBrowserPssKb` | {'int': 3415} |
| `chromeGpuPssKb` | {'int': 3415} |
| `chromeOtherPssKb` | {'int': 3415} |
| `chromeProcesses` | {'int': 3415} |
| `chromeProfiles` | {'int': 3415} |
| `chromeRendererMaxPssKb` | {'int': 3415} |
| `chromeRendererPssKb` | {'int': 3415} |
| `chromeRenderers` | {'int': 3415} |
| `chromeTabs` | {'int': 3415} |
| `chromeTabsProbedProfiles` | {'int': 3415} |
| `chromeUtilityPssKb` | {'int': 3415} |
| `desktopPssKb` | {'int': 3415} |
| `hostPssKb` | {'int': 3415} |
| `kind` | {'str': 3415} |
| `memAvailableKb` | {'int': 3415} |
| `memTotalKb` | {'int': 3415} |
| `otherPssKb` | {'int': 3415} |
| `processes` | {'int': 3415} |
| `pssFallbackProcesses` | {'int': 3415} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
