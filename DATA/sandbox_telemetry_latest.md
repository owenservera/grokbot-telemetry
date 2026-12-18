# sandbox_telemetry_parse — 2026-12-18 15:46:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5925328 lines=12854
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5779 |
| `process_role_sample` | 5779 |
| `store_fuse_start` | 1286 |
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
| `chromeBrowserPssKb` | {'int': 5779} |
| `chromeGpuPssKb` | {'int': 5779} |
| `chromeOtherPssKb` | {'int': 5779} |
| `chromeProcesses` | {'int': 5779} |
| `chromeProfiles` | {'int': 5779} |
| `chromeRendererMaxPssKb` | {'int': 5779} |
| `chromeRendererPssKb` | {'int': 5779} |
| `chromeRenderers` | {'int': 5779} |
| `chromeTabs` | {'int': 5779} |
| `chromeTabsProbedProfiles` | {'int': 5779} |
| `chromeUtilityPssKb` | {'int': 5779} |
| `desktopPssKb` | {'int': 5779} |
| `hostPssKb` | {'int': 5779} |
| `kind` | {'str': 5779} |
| `memAvailableKb` | {'int': 5779} |
| `memTotalKb` | {'int': 5779} |
| `otherPssKb` | {'int': 5779} |
| `processes` | {'int': 5779} |
| `pssFallbackProcesses` | {'int': 5779} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5779} |
| `boundedLogPssKb` | {'int': 5779} |
| `boxNodeOtherPssKb` | {'int': 5779} |
| `cookiePersistPssKb` | {'int': 5779} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5779} |
| `execDaemonWindowProcesses` | {'int': 5779} |
| `execDaemonWindowPssKb` | {'int': 5779} |
| `kind` | {'str': 5779} |
| `playwrightServerPssKb` | {'int': 5779} |
| `playwrightWorkerPssKb` | {'int': 5779} |
| `sandHostPssKb` | {'int': 5779} |
| `sessionSyncPssKb` | {'int': 5779} |
| `supervisorPssKb` | {'int': 5779} |
| `uaGovernorPssKb` | {'int': 5779} |
| `unrecognizedNodeProcesses` | {'int': 5779} |
| `unrecognizedNodePssKb` | {'int': 5779} |
| `webBotAuthPssKb` | {'int': 5779} |
| `windowRouterPssKb` | {'int': 5779} |
| `xfcePanelPssKb` | {'int': 5779} |
| `xvfbPssKb` | {'int': 5779} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1286} |
| `kind` | {'str': 1286} |
| `source` | {'str': 1286} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5779 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
