# sandbox_telemetry_parse — 2026-12-17 16:30:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4919211 lines=10683
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4796 |
| `process_role_sample` | 4796 |
| `store_fuse_start` | 1081 |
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
| `chromeBrowserPssKb` | {'int': 4796} |
| `chromeGpuPssKb` | {'int': 4796} |
| `chromeOtherPssKb` | {'int': 4796} |
| `chromeProcesses` | {'int': 4796} |
| `chromeProfiles` | {'int': 4796} |
| `chromeRendererMaxPssKb` | {'int': 4796} |
| `chromeRendererPssKb` | {'int': 4796} |
| `chromeRenderers` | {'int': 4796} |
| `chromeTabs` | {'int': 4796} |
| `chromeTabsProbedProfiles` | {'int': 4796} |
| `chromeUtilityPssKb` | {'int': 4796} |
| `desktopPssKb` | {'int': 4796} |
| `hostPssKb` | {'int': 4796} |
| `kind` | {'str': 4796} |
| `memAvailableKb` | {'int': 4796} |
| `memTotalKb` | {'int': 4796} |
| `otherPssKb` | {'int': 4796} |
| `processes` | {'int': 4796} |
| `pssFallbackProcesses` | {'int': 4796} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4796} |
| `boundedLogPssKb` | {'int': 4796} |
| `boxNodeOtherPssKb` | {'int': 4796} |
| `cookiePersistPssKb` | {'int': 4796} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4796} |
| `execDaemonWindowProcesses` | {'int': 4796} |
| `execDaemonWindowPssKb` | {'int': 4796} |
| `kind` | {'str': 4796} |
| `playwrightServerPssKb` | {'int': 4796} |
| `playwrightWorkerPssKb` | {'int': 4796} |
| `sandHostPssKb` | {'int': 4796} |
| `sessionSyncPssKb` | {'int': 4796} |
| `supervisorPssKb` | {'int': 4796} |
| `uaGovernorPssKb` | {'int': 4796} |
| `unrecognizedNodeProcesses` | {'int': 4796} |
| `unrecognizedNodePssKb` | {'int': 4796} |
| `webBotAuthPssKb` | {'int': 4796} |
| `windowRouterPssKb` | {'int': 4796} |
| `xfcePanelPssKb` | {'int': 4796} |
| `xvfbPssKb` | {'int': 4796} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1081} |
| `kind` | {'str': 1081} |
| `source` | {'str': 1081} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4796 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
