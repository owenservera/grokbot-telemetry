# sandbox_telemetry_parse — 2026-12-14 17:33:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1783588 lines=3932
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1742 |
| `process_role_sample` | 1742 |
| `store_fuse_start` | 440 |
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
| `chromeBrowserPssKb` | {'int': 1742} |
| `chromeGpuPssKb` | {'int': 1742} |
| `chromeOtherPssKb` | {'int': 1742} |
| `chromeProcesses` | {'int': 1742} |
| `chromeProfiles` | {'int': 1742} |
| `chromeRendererMaxPssKb` | {'int': 1742} |
| `chromeRendererPssKb` | {'int': 1742} |
| `chromeRenderers` | {'int': 1742} |
| `chromeTabs` | {'int': 1742} |
| `chromeTabsProbedProfiles` | {'int': 1742} |
| `chromeUtilityPssKb` | {'int': 1742} |
| `desktopPssKb` | {'int': 1742} |
| `hostPssKb` | {'int': 1742} |
| `kind` | {'str': 1742} |
| `memAvailableKb` | {'int': 1742} |
| `memTotalKb` | {'int': 1742} |
| `otherPssKb` | {'int': 1742} |
| `processes` | {'int': 1742} |
| `pssFallbackProcesses` | {'int': 1742} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1742} |
| `boundedLogPssKb` | {'int': 1742} |
| `boxNodeOtherPssKb` | {'int': 1742} |
| `cookiePersistPssKb` | {'int': 1742} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1742} |
| `execDaemonWindowProcesses` | {'int': 1742} |
| `execDaemonWindowPssKb` | {'int': 1742} |
| `kind` | {'str': 1742} |
| `playwrightServerPssKb` | {'int': 1742} |
| `playwrightWorkerPssKb` | {'int': 1742} |
| `sandHostPssKb` | {'int': 1742} |
| `sessionSyncPssKb` | {'int': 1742} |
| `supervisorPssKb` | {'int': 1742} |
| `uaGovernorPssKb` | {'int': 1742} |
| `unrecognizedNodeProcesses` | {'int': 1742} |
| `unrecognizedNodePssKb` | {'int': 1742} |
| `webBotAuthPssKb` | {'int': 1742} |
| `windowRouterPssKb` | {'int': 1742} |
| `xfcePanelPssKb` | {'int': 1742} |
| `xvfbPssKb` | {'int': 1742} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 440} |
| `kind` | {'str': 440} |
| `source` | {'str': 440} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1742 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
