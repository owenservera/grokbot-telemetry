# sandbox_telemetry_parse — 2026-11-30 14:08:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1889270 lines=4182
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4174 |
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
| `chromeBrowserPssKb` | {'int': 4174} |
| `chromeGpuPssKb` | {'int': 4174} |
| `chromeOtherPssKb` | {'int': 4174} |
| `chromeProcesses` | {'int': 4174} |
| `chromeProfiles` | {'int': 4174} |
| `chromeRendererMaxPssKb` | {'int': 4174} |
| `chromeRendererPssKb` | {'int': 4174} |
| `chromeRenderers` | {'int': 4174} |
| `chromeTabs` | {'int': 4174} |
| `chromeTabsProbedProfiles` | {'int': 4174} |
| `chromeUtilityPssKb` | {'int': 4174} |
| `desktopPssKb` | {'int': 4174} |
| `hostPssKb` | {'int': 4174} |
| `kind` | {'str': 4174} |
| `memAvailableKb` | {'int': 4174} |
| `memTotalKb` | {'int': 4174} |
| `otherPssKb` | {'int': 4174} |
| `processes` | {'int': 4174} |
| `pssFallbackProcesses` | {'int': 4174} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
