# sandbox_telemetry_parse — 2026-12-22 18:02:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7779729 lines=16876
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7590 |
| `process_role_sample` | 7590 |
| `store_fuse_start` | 1684 |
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
| `chromeBrowserPssKb` | {'int': 7590} |
| `chromeGpuPssKb` | {'int': 7590} |
| `chromeOtherPssKb` | {'int': 7590} |
| `chromeProcesses` | {'int': 7590} |
| `chromeProfiles` | {'int': 7590} |
| `chromeRendererMaxPssKb` | {'int': 7590} |
| `chromeRendererPssKb` | {'int': 7590} |
| `chromeRenderers` | {'int': 7590} |
| `chromeTabs` | {'int': 7590} |
| `chromeTabsProbedProfiles` | {'int': 7590} |
| `chromeUtilityPssKb` | {'int': 7590} |
| `desktopPssKb` | {'int': 7590} |
| `hostPssKb` | {'int': 7590} |
| `kind` | {'str': 7590} |
| `memAvailableKb` | {'int': 7590} |
| `memTotalKb` | {'int': 7590} |
| `otherPssKb` | {'int': 7590} |
| `processes` | {'int': 7590} |
| `pssFallbackProcesses` | {'int': 7590} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7590} |
| `boundedLogPssKb` | {'int': 7590} |
| `boxNodeOtherPssKb` | {'int': 7590} |
| `cookiePersistPssKb` | {'int': 7590} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7590} |
| `execDaemonWindowProcesses` | {'int': 7590} |
| `execDaemonWindowPssKb` | {'int': 7590} |
| `kind` | {'str': 7590} |
| `playwrightServerPssKb` | {'int': 7590} |
| `playwrightWorkerPssKb` | {'int': 7590} |
| `sandHostPssKb` | {'int': 7590} |
| `sessionSyncPssKb` | {'int': 7590} |
| `supervisorPssKb` | {'int': 7590} |
| `uaGovernorPssKb` | {'int': 7590} |
| `unrecognizedNodeProcesses` | {'int': 7590} |
| `unrecognizedNodePssKb` | {'int': 7590} |
| `webBotAuthPssKb` | {'int': 7590} |
| `windowRouterPssKb` | {'int': 7590} |
| `xfcePanelPssKb` | {'int': 7590} |
| `xvfbPssKb` | {'int': 7590} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1684} |
| `kind` | {'str': 1684} |
| `source` | {'str': 1684} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7590 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
