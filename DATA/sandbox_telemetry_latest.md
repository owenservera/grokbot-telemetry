# sandbox_telemetry_parse — 2026-12-22 21:47:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7931174 lines=17207
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7737 |
| `process_role_sample` | 7737 |
| `store_fuse_start` | 1721 |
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
| `chromeBrowserPssKb` | {'int': 7737} |
| `chromeGpuPssKb` | {'int': 7737} |
| `chromeOtherPssKb` | {'int': 7737} |
| `chromeProcesses` | {'int': 7737} |
| `chromeProfiles` | {'int': 7737} |
| `chromeRendererMaxPssKb` | {'int': 7737} |
| `chromeRendererPssKb` | {'int': 7737} |
| `chromeRenderers` | {'int': 7737} |
| `chromeTabs` | {'int': 7737} |
| `chromeTabsProbedProfiles` | {'int': 7737} |
| `chromeUtilityPssKb` | {'int': 7737} |
| `desktopPssKb` | {'int': 7737} |
| `hostPssKb` | {'int': 7737} |
| `kind` | {'str': 7737} |
| `memAvailableKb` | {'int': 7737} |
| `memTotalKb` | {'int': 7737} |
| `otherPssKb` | {'int': 7737} |
| `processes` | {'int': 7737} |
| `pssFallbackProcesses` | {'int': 7737} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7737} |
| `boundedLogPssKb` | {'int': 7737} |
| `boxNodeOtherPssKb` | {'int': 7737} |
| `cookiePersistPssKb` | {'int': 7737} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7737} |
| `execDaemonWindowProcesses` | {'int': 7737} |
| `execDaemonWindowPssKb` | {'int': 7737} |
| `kind` | {'str': 7737} |
| `playwrightServerPssKb` | {'int': 7737} |
| `playwrightWorkerPssKb` | {'int': 7737} |
| `sandHostPssKb` | {'int': 7737} |
| `sessionSyncPssKb` | {'int': 7737} |
| `supervisorPssKb` | {'int': 7737} |
| `uaGovernorPssKb` | {'int': 7737} |
| `unrecognizedNodeProcesses` | {'int': 7737} |
| `unrecognizedNodePssKb` | {'int': 7737} |
| `webBotAuthPssKb` | {'int': 7737} |
| `windowRouterPssKb` | {'int': 7737} |
| `xfcePanelPssKb` | {'int': 7737} |
| `xvfbPssKb` | {'int': 7737} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1721} |
| `kind` | {'str': 1721} |
| `source` | {'str': 1721} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7737 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
