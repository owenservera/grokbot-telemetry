# sandbox_telemetry_parse — 2026-12-22 02:49:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7160202 lines=15527
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6987 |
| `process_role_sample` | 6987 |
| `store_fuse_start` | 1541 |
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
| `chromeBrowserPssKb` | {'int': 6987} |
| `chromeGpuPssKb` | {'int': 6987} |
| `chromeOtherPssKb` | {'int': 6987} |
| `chromeProcesses` | {'int': 6987} |
| `chromeProfiles` | {'int': 6987} |
| `chromeRendererMaxPssKb` | {'int': 6987} |
| `chromeRendererPssKb` | {'int': 6987} |
| `chromeRenderers` | {'int': 6987} |
| `chromeTabs` | {'int': 6987} |
| `chromeTabsProbedProfiles` | {'int': 6987} |
| `chromeUtilityPssKb` | {'int': 6987} |
| `desktopPssKb` | {'int': 6987} |
| `hostPssKb` | {'int': 6987} |
| `kind` | {'str': 6987} |
| `memAvailableKb` | {'int': 6987} |
| `memTotalKb` | {'int': 6987} |
| `otherPssKb` | {'int': 6987} |
| `processes` | {'int': 6987} |
| `pssFallbackProcesses` | {'int': 6987} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6987} |
| `boundedLogPssKb` | {'int': 6987} |
| `boxNodeOtherPssKb` | {'int': 6987} |
| `cookiePersistPssKb` | {'int': 6987} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6987} |
| `execDaemonWindowProcesses` | {'int': 6987} |
| `execDaemonWindowPssKb` | {'int': 6987} |
| `kind` | {'str': 6987} |
| `playwrightServerPssKb` | {'int': 6987} |
| `playwrightWorkerPssKb` | {'int': 6987} |
| `sandHostPssKb` | {'int': 6987} |
| `sessionSyncPssKb` | {'int': 6987} |
| `supervisorPssKb` | {'int': 6987} |
| `uaGovernorPssKb` | {'int': 6987} |
| `unrecognizedNodeProcesses` | {'int': 6987} |
| `unrecognizedNodePssKb` | {'int': 6987} |
| `webBotAuthPssKb` | {'int': 6987} |
| `windowRouterPssKb` | {'int': 6987} |
| `xfcePanelPssKb` | {'int': 6987} |
| `xvfbPssKb` | {'int': 6987} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1541} |
| `kind` | {'str': 1541} |
| `source` | {'str': 1541} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6987 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
