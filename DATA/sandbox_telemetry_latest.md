# sandbox_telemetry_parse — 2026-12-23 06:35:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8304806 lines=18009
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8101 |
| `process_role_sample` | 8101 |
| `store_fuse_start` | 1795 |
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
| `chromeBrowserPssKb` | {'int': 8101} |
| `chromeGpuPssKb` | {'int': 8101} |
| `chromeOtherPssKb` | {'int': 8101} |
| `chromeProcesses` | {'int': 8101} |
| `chromeProfiles` | {'int': 8101} |
| `chromeRendererMaxPssKb` | {'int': 8101} |
| `chromeRendererPssKb` | {'int': 8101} |
| `chromeRenderers` | {'int': 8101} |
| `chromeTabs` | {'int': 8101} |
| `chromeTabsProbedProfiles` | {'int': 8101} |
| `chromeUtilityPssKb` | {'int': 8101} |
| `desktopPssKb` | {'int': 8101} |
| `hostPssKb` | {'int': 8101} |
| `kind` | {'str': 8101} |
| `memAvailableKb` | {'int': 8101} |
| `memTotalKb` | {'int': 8101} |
| `otherPssKb` | {'int': 8101} |
| `processes` | {'int': 8101} |
| `pssFallbackProcesses` | {'int': 8101} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8101} |
| `boundedLogPssKb` | {'int': 8101} |
| `boxNodeOtherPssKb` | {'int': 8101} |
| `cookiePersistPssKb` | {'int': 8101} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8101} |
| `execDaemonWindowProcesses` | {'int': 8101} |
| `execDaemonWindowPssKb` | {'int': 8101} |
| `kind` | {'str': 8101} |
| `playwrightServerPssKb` | {'int': 8101} |
| `playwrightWorkerPssKb` | {'int': 8101} |
| `sandHostPssKb` | {'int': 8101} |
| `sessionSyncPssKb` | {'int': 8101} |
| `supervisorPssKb` | {'int': 8101} |
| `uaGovernorPssKb` | {'int': 8101} |
| `unrecognizedNodeProcesses` | {'int': 8101} |
| `unrecognizedNodePssKb` | {'int': 8101} |
| `webBotAuthPssKb` | {'int': 8101} |
| `windowRouterPssKb` | {'int': 8101} |
| `xfcePanelPssKb` | {'int': 8101} |
| `xvfbPssKb` | {'int': 8101} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1795} |
| `kind` | {'str': 1795} |
| `source` | {'str': 1795} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8101 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
