# sandbox_telemetry_parse — 2026-12-22 08:15:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7390693 lines=16029
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7212 |
| `process_role_sample` | 7212 |
| `store_fuse_start` | 1593 |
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
| `chromeBrowserPssKb` | {'int': 7212} |
| `chromeGpuPssKb` | {'int': 7212} |
| `chromeOtherPssKb` | {'int': 7212} |
| `chromeProcesses` | {'int': 7212} |
| `chromeProfiles` | {'int': 7212} |
| `chromeRendererMaxPssKb` | {'int': 7212} |
| `chromeRendererPssKb` | {'int': 7212} |
| `chromeRenderers` | {'int': 7212} |
| `chromeTabs` | {'int': 7212} |
| `chromeTabsProbedProfiles` | {'int': 7212} |
| `chromeUtilityPssKb` | {'int': 7212} |
| `desktopPssKb` | {'int': 7212} |
| `hostPssKb` | {'int': 7212} |
| `kind` | {'str': 7212} |
| `memAvailableKb` | {'int': 7212} |
| `memTotalKb` | {'int': 7212} |
| `otherPssKb` | {'int': 7212} |
| `processes` | {'int': 7212} |
| `pssFallbackProcesses` | {'int': 7212} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7212} |
| `boundedLogPssKb` | {'int': 7212} |
| `boxNodeOtherPssKb` | {'int': 7212} |
| `cookiePersistPssKb` | {'int': 7212} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7212} |
| `execDaemonWindowProcesses` | {'int': 7212} |
| `execDaemonWindowPssKb` | {'int': 7212} |
| `kind` | {'str': 7212} |
| `playwrightServerPssKb` | {'int': 7212} |
| `playwrightWorkerPssKb` | {'int': 7212} |
| `sandHostPssKb` | {'int': 7212} |
| `sessionSyncPssKb` | {'int': 7212} |
| `supervisorPssKb` | {'int': 7212} |
| `uaGovernorPssKb` | {'int': 7212} |
| `unrecognizedNodeProcesses` | {'int': 7212} |
| `unrecognizedNodePssKb` | {'int': 7212} |
| `webBotAuthPssKb` | {'int': 7212} |
| `windowRouterPssKb` | {'int': 7212} |
| `xfcePanelPssKb` | {'int': 7212} |
| `xvfbPssKb` | {'int': 7212} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1593} |
| `kind` | {'str': 1593} |
| `source` | {'str': 1593} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7212 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
