# sandbox_telemetry_parse — 2026-12-08 20:52:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2913291 lines=6451
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6437 |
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
| `chromeBrowserPssKb` | {'int': 6437} |
| `chromeGpuPssKb` | {'int': 6437} |
| `chromeOtherPssKb` | {'int': 6437} |
| `chromeProcesses` | {'int': 6437} |
| `chromeProfiles` | {'int': 6437} |
| `chromeRendererMaxPssKb` | {'int': 6437} |
| `chromeRendererPssKb` | {'int': 6437} |
| `chromeRenderers` | {'int': 6437} |
| `chromeTabs` | {'int': 6437} |
| `chromeTabsProbedProfiles` | {'int': 6437} |
| `chromeUtilityPssKb` | {'int': 6437} |
| `desktopPssKb` | {'int': 6437} |
| `hostPssKb` | {'int': 6437} |
| `kind` | {'str': 6437} |
| `memAvailableKb` | {'int': 6437} |
| `memTotalKb` | {'int': 6437} |
| `otherPssKb` | {'int': 6437} |
| `processes` | {'int': 6437} |
| `pssFallbackProcesses` | {'int': 6437} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
