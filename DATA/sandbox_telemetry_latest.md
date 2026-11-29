# sandbox_telemetry_parse — 2026-11-29 08:18:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1297405 lines=2874
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2866 |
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
| `chromeBrowserPssKb` | {'int': 2866} |
| `chromeGpuPssKb` | {'int': 2866} |
| `chromeOtherPssKb` | {'int': 2866} |
| `chromeProcesses` | {'int': 2866} |
| `chromeProfiles` | {'int': 2866} |
| `chromeRendererMaxPssKb` | {'int': 2866} |
| `chromeRendererPssKb` | {'int': 2866} |
| `chromeRenderers` | {'int': 2866} |
| `chromeTabs` | {'int': 2866} |
| `chromeTabsProbedProfiles` | {'int': 2866} |
| `chromeUtilityPssKb` | {'int': 2866} |
| `desktopPssKb` | {'int': 2866} |
| `hostPssKb` | {'int': 2866} |
| `kind` | {'str': 2866} |
| `memAvailableKb` | {'int': 2866} |
| `memTotalKb` | {'int': 2866} |
| `otherPssKb` | {'int': 2866} |
| `processes` | {'int': 2866} |
| `pssFallbackProcesses` | {'int': 2866} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
