# sandbox_telemetry_parse — 2026-12-09 06:19:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3098267 lines=6860
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6846 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6846} |
| `chromeGpuPssKb` | {'int': 6846} |
| `chromeOtherPssKb` | {'int': 6846} |
| `chromeProcesses` | {'int': 6846} |
| `chromeProfiles` | {'int': 6846} |
| `chromeRendererMaxPssKb` | {'int': 6846} |
| `chromeRendererPssKb` | {'int': 6846} |
| `chromeRenderers` | {'int': 6846} |
| `chromeTabs` | {'int': 6846} |
| `chromeTabsProbedProfiles` | {'int': 6846} |
| `chromeUtilityPssKb` | {'int': 6846} |
| `desktopPssKb` | {'int': 6846} |
| `hostPssKb` | {'int': 6846} |
| `kind` | {'str': 6846} |
| `memAvailableKb` | {'int': 6846} |
| `memTotalKb` | {'int': 6846} |
| `otherPssKb` | {'int': 6846} |
| `processes` | {'int': 6846} |
| `pssFallbackProcesses` | {'int': 6846} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
