# sandbox_telemetry_parse — 2026-12-01 00:33:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2090107 lines=4626
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4618 |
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
| `chromeBrowserPssKb` | {'int': 4618} |
| `chromeGpuPssKb` | {'int': 4618} |
| `chromeOtherPssKb` | {'int': 4618} |
| `chromeProcesses` | {'int': 4618} |
| `chromeProfiles` | {'int': 4618} |
| `chromeRendererMaxPssKb` | {'int': 4618} |
| `chromeRendererPssKb` | {'int': 4618} |
| `chromeRenderers` | {'int': 4618} |
| `chromeTabs` | {'int': 4618} |
| `chromeTabsProbedProfiles` | {'int': 4618} |
| `chromeUtilityPssKb` | {'int': 4618} |
| `desktopPssKb` | {'int': 4618} |
| `hostPssKb` | {'int': 4618} |
| `kind` | {'str': 4618} |
| `memAvailableKb` | {'int': 4618} |
| `memTotalKb` | {'int': 4618} |
| `otherPssKb` | {'int': 4618} |
| `processes` | {'int': 4618} |
| `pssFallbackProcesses` | {'int': 4618} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
