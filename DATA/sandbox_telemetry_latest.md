# sandbox_telemetry_parse — 2026-12-01 20:03:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2450684 lines=5425
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5415 |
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
| `chromeBrowserPssKb` | {'int': 5415} |
| `chromeGpuPssKb` | {'int': 5415} |
| `chromeOtherPssKb` | {'int': 5415} |
| `chromeProcesses` | {'int': 5415} |
| `chromeProfiles` | {'int': 5415} |
| `chromeRendererMaxPssKb` | {'int': 5415} |
| `chromeRendererPssKb` | {'int': 5415} |
| `chromeRenderers` | {'int': 5415} |
| `chromeTabs` | {'int': 5415} |
| `chromeTabsProbedProfiles` | {'int': 5415} |
| `chromeUtilityPssKb` | {'int': 5415} |
| `desktopPssKb` | {'int': 5415} |
| `hostPssKb` | {'int': 5415} |
| `kind` | {'str': 5415} |
| `memAvailableKb` | {'int': 5415} |
| `memTotalKb` | {'int': 5415} |
| `otherPssKb` | {'int': 5415} |
| `processes` | {'int': 5415} |
| `pssFallbackProcesses` | {'int': 5415} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
