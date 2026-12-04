# sandbox_telemetry_parse — 2026-12-04 20:33:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1042986 lines=2316
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2304 |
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
| `chromeBrowserPssKb` | {'int': 2304} |
| `chromeGpuPssKb` | {'int': 2304} |
| `chromeOtherPssKb` | {'int': 2304} |
| `chromeProcesses` | {'int': 2304} |
| `chromeProfiles` | {'int': 2304} |
| `chromeRendererMaxPssKb` | {'int': 2304} |
| `chromeRendererPssKb` | {'int': 2304} |
| `chromeRenderers` | {'int': 2304} |
| `chromeTabs` | {'int': 2304} |
| `chromeTabsProbedProfiles` | {'int': 2304} |
| `chromeUtilityPssKb` | {'int': 2304} |
| `desktopPssKb` | {'int': 2304} |
| `hostPssKb` | {'int': 2304} |
| `kind` | {'str': 2304} |
| `memAvailableKb` | {'int': 2304} |
| `memTotalKb` | {'int': 2304} |
| `otherPssKb` | {'int': 2304} |
| `processes` | {'int': 2304} |
| `pssFallbackProcesses` | {'int': 2304} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
