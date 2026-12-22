# sandbox_telemetry_parse — 2026-12-22 20:03:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7860038 lines=17051
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7668 |
| `process_role_sample` | 7668 |
| `store_fuse_start` | 1703 |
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
| `chromeBrowserPssKb` | {'int': 7668} |
| `chromeGpuPssKb` | {'int': 7668} |
| `chromeOtherPssKb` | {'int': 7668} |
| `chromeProcesses` | {'int': 7668} |
| `chromeProfiles` | {'int': 7668} |
| `chromeRendererMaxPssKb` | {'int': 7668} |
| `chromeRendererPssKb` | {'int': 7668} |
| `chromeRenderers` | {'int': 7668} |
| `chromeTabs` | {'int': 7668} |
| `chromeTabsProbedProfiles` | {'int': 7668} |
| `chromeUtilityPssKb` | {'int': 7668} |
| `desktopPssKb` | {'int': 7668} |
| `hostPssKb` | {'int': 7668} |
| `kind` | {'str': 7668} |
| `memAvailableKb` | {'int': 7668} |
| `memTotalKb` | {'int': 7668} |
| `otherPssKb` | {'int': 7668} |
| `processes` | {'int': 7668} |
| `pssFallbackProcesses` | {'int': 7668} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7668} |
| `boundedLogPssKb` | {'int': 7668} |
| `boxNodeOtherPssKb` | {'int': 7668} |
| `cookiePersistPssKb` | {'int': 7668} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7668} |
| `execDaemonWindowProcesses` | {'int': 7668} |
| `execDaemonWindowPssKb` | {'int': 7668} |
| `kind` | {'str': 7668} |
| `playwrightServerPssKb` | {'int': 7668} |
| `playwrightWorkerPssKb` | {'int': 7668} |
| `sandHostPssKb` | {'int': 7668} |
| `sessionSyncPssKb` | {'int': 7668} |
| `supervisorPssKb` | {'int': 7668} |
| `uaGovernorPssKb` | {'int': 7668} |
| `unrecognizedNodeProcesses` | {'int': 7668} |
| `unrecognizedNodePssKb` | {'int': 7668} |
| `webBotAuthPssKb` | {'int': 7668} |
| `windowRouterPssKb` | {'int': 7668} |
| `xfcePanelPssKb` | {'int': 7668} |
| `xvfbPssKb` | {'int': 7668} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1703} |
| `kind` | {'str': 1703} |
| `source` | {'str': 1703} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7668 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
