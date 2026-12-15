# sandbox_telemetry_parse — 2026-12-15 10:32:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2498012 lines=5486
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2437 |
| `process_role_sample` | 2437 |
| `store_fuse_start` | 604 |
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
| `chromeBrowserPssKb` | {'int': 2437} |
| `chromeGpuPssKb` | {'int': 2437} |
| `chromeOtherPssKb` | {'int': 2437} |
| `chromeProcesses` | {'int': 2437} |
| `chromeProfiles` | {'int': 2437} |
| `chromeRendererMaxPssKb` | {'int': 2437} |
| `chromeRendererPssKb` | {'int': 2437} |
| `chromeRenderers` | {'int': 2437} |
| `chromeTabs` | {'int': 2437} |
| `chromeTabsProbedProfiles` | {'int': 2437} |
| `chromeUtilityPssKb` | {'int': 2437} |
| `desktopPssKb` | {'int': 2437} |
| `hostPssKb` | {'int': 2437} |
| `kind` | {'str': 2437} |
| `memAvailableKb` | {'int': 2437} |
| `memTotalKb` | {'int': 2437} |
| `otherPssKb` | {'int': 2437} |
| `processes` | {'int': 2437} |
| `pssFallbackProcesses` | {'int': 2437} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2437} |
| `boundedLogPssKb` | {'int': 2437} |
| `boxNodeOtherPssKb` | {'int': 2437} |
| `cookiePersistPssKb` | {'int': 2437} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2437} |
| `execDaemonWindowProcesses` | {'int': 2437} |
| `execDaemonWindowPssKb` | {'int': 2437} |
| `kind` | {'str': 2437} |
| `playwrightServerPssKb` | {'int': 2437} |
| `playwrightWorkerPssKb` | {'int': 2437} |
| `sandHostPssKb` | {'int': 2437} |
| `sessionSyncPssKb` | {'int': 2437} |
| `supervisorPssKb` | {'int': 2437} |
| `uaGovernorPssKb` | {'int': 2437} |
| `unrecognizedNodeProcesses` | {'int': 2437} |
| `unrecognizedNodePssKb` | {'int': 2437} |
| `webBotAuthPssKb` | {'int': 2437} |
| `windowRouterPssKb` | {'int': 2437} |
| `xfcePanelPssKb` | {'int': 2437} |
| `xvfbPssKb` | {'int': 2437} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 604} |
| `kind` | {'str': 604} |
| `source` | {'str': 604} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2437 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
