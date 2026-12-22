# sandbox_telemetry_parse — 2026-12-22 02:31:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7146979 lines=15499
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6974 |
| `process_role_sample` | 6974 |
| `store_fuse_start` | 1539 |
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
| `chromeBrowserPssKb` | {'int': 6974} |
| `chromeGpuPssKb` | {'int': 6974} |
| `chromeOtherPssKb` | {'int': 6974} |
| `chromeProcesses` | {'int': 6974} |
| `chromeProfiles` | {'int': 6974} |
| `chromeRendererMaxPssKb` | {'int': 6974} |
| `chromeRendererPssKb` | {'int': 6974} |
| `chromeRenderers` | {'int': 6974} |
| `chromeTabs` | {'int': 6974} |
| `chromeTabsProbedProfiles` | {'int': 6974} |
| `chromeUtilityPssKb` | {'int': 6974} |
| `desktopPssKb` | {'int': 6974} |
| `hostPssKb` | {'int': 6974} |
| `kind` | {'str': 6974} |
| `memAvailableKb` | {'int': 6974} |
| `memTotalKb` | {'int': 6974} |
| `otherPssKb` | {'int': 6974} |
| `processes` | {'int': 6974} |
| `pssFallbackProcesses` | {'int': 6974} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6974} |
| `boundedLogPssKb` | {'int': 6974} |
| `boxNodeOtherPssKb` | {'int': 6974} |
| `cookiePersistPssKb` | {'int': 6974} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6974} |
| `execDaemonWindowProcesses` | {'int': 6974} |
| `execDaemonWindowPssKb` | {'int': 6974} |
| `kind` | {'str': 6974} |
| `playwrightServerPssKb` | {'int': 6974} |
| `playwrightWorkerPssKb` | {'int': 6974} |
| `sandHostPssKb` | {'int': 6974} |
| `sessionSyncPssKb` | {'int': 6974} |
| `supervisorPssKb` | {'int': 6974} |
| `uaGovernorPssKb` | {'int': 6974} |
| `unrecognizedNodeProcesses` | {'int': 6974} |
| `unrecognizedNodePssKb` | {'int': 6974} |
| `webBotAuthPssKb` | {'int': 6974} |
| `windowRouterPssKb` | {'int': 6974} |
| `xfcePanelPssKb` | {'int': 6974} |
| `xvfbPssKb` | {'int': 6974} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1539} |
| `kind` | {'str': 1539} |
| `source` | {'str': 1539} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6974 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
