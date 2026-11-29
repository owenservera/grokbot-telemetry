# sandbox_telemetry_parse — 2026-11-29 13:11:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1402356 lines=3106
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3098 |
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
| `chromeBrowserPssKb` | {'int': 3098} |
| `chromeGpuPssKb` | {'int': 3098} |
| `chromeOtherPssKb` | {'int': 3098} |
| `chromeProcesses` | {'int': 3098} |
| `chromeProfiles` | {'int': 3098} |
| `chromeRendererMaxPssKb` | {'int': 3098} |
| `chromeRendererPssKb` | {'int': 3098} |
| `chromeRenderers` | {'int': 3098} |
| `chromeTabs` | {'int': 3098} |
| `chromeTabsProbedProfiles` | {'int': 3098} |
| `chromeUtilityPssKb` | {'int': 3098} |
| `desktopPssKb` | {'int': 3098} |
| `hostPssKb` | {'int': 3098} |
| `kind` | {'str': 3098} |
| `memAvailableKb` | {'int': 3098} |
| `memTotalKb` | {'int': 3098} |
| `otherPssKb` | {'int': 3098} |
| `processes` | {'int': 3098} |
| `pssFallbackProcesses` | {'int': 3098} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
