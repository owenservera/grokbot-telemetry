# sandbox_telemetry_parse — 2026-11-29 21:53:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1575743 lines=3489
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3481 |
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
| `chromeBrowserPssKb` | {'int': 3481} |
| `chromeGpuPssKb` | {'int': 3481} |
| `chromeOtherPssKb` | {'int': 3481} |
| `chromeProcesses` | {'int': 3481} |
| `chromeProfiles` | {'int': 3481} |
| `chromeRendererMaxPssKb` | {'int': 3481} |
| `chromeRendererPssKb` | {'int': 3481} |
| `chromeRenderers` | {'int': 3481} |
| `chromeTabs` | {'int': 3481} |
| `chromeTabsProbedProfiles` | {'int': 3481} |
| `chromeUtilityPssKb` | {'int': 3481} |
| `desktopPssKb` | {'int': 3481} |
| `hostPssKb` | {'int': 3481} |
| `kind` | {'str': 3481} |
| `memAvailableKb` | {'int': 3481} |
| `memTotalKb` | {'int': 3481} |
| `otherPssKb` | {'int': 3481} |
| `processes` | {'int': 3481} |
| `pssFallbackProcesses` | {'int': 3481} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
