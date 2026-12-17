# sandbox_telemetry_parse — 2026-12-17 15:14:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4863783 lines=10564
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4742 |
| `process_role_sample` | 4742 |
| `store_fuse_start` | 1070 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 4742} |
| `chromeGpuPssKb` | {'int': 4742} |
| `chromeOtherPssKb` | {'int': 4742} |
| `chromeProcesses` | {'int': 4742} |
| `chromeProfiles` | {'int': 4742} |
| `chromeRendererMaxPssKb` | {'int': 4742} |
| `chromeRendererPssKb` | {'int': 4742} |
| `chromeRenderers` | {'int': 4742} |
| `chromeTabs` | {'int': 4742} |
| `chromeTabsProbedProfiles` | {'int': 4742} |
| `chromeUtilityPssKb` | {'int': 4742} |
| `desktopPssKb` | {'int': 4742} |
| `hostPssKb` | {'int': 4742} |
| `kind` | {'str': 4742} |
| `memAvailableKb` | {'int': 4742} |
| `memTotalKb` | {'int': 4742} |
| `otherPssKb` | {'int': 4742} |
| `processes` | {'int': 4742} |
| `pssFallbackProcesses` | {'int': 4742} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4742} |
| `boundedLogPssKb` | {'int': 4742} |
| `boxNodeOtherPssKb` | {'int': 4742} |
| `cookiePersistPssKb` | {'int': 4742} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4742} |
| `execDaemonWindowProcesses` | {'int': 4742} |
| `execDaemonWindowPssKb` | {'int': 4742} |
| `kind` | {'str': 4742} |
| `playwrightServerPssKb` | {'int': 4742} |
| `playwrightWorkerPssKb` | {'int': 4742} |
| `sandHostPssKb` | {'int': 4742} |
| `sessionSyncPssKb` | {'int': 4742} |
| `supervisorPssKb` | {'int': 4742} |
| `uaGovernorPssKb` | {'int': 4742} |
| `unrecognizedNodeProcesses` | {'int': 4742} |
| `unrecognizedNodePssKb` | {'int': 4742} |
| `webBotAuthPssKb` | {'int': 4742} |
| `windowRouterPssKb` | {'int': 4742} |
| `xfcePanelPssKb` | {'int': 4742} |
| `xvfbPssKb` | {'int': 4742} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1070} |
| `kind` | {'str': 1070} |
| `source` | {'str': 1070} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4742 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
