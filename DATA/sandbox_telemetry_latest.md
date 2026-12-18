# sandbox_telemetry_parse — 2026-12-18 20:52:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6130326 lines=13304
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5979 |
| `process_role_sample` | 5979 |
| `store_fuse_start` | 1336 |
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
| `chromeBrowserPssKb` | {'int': 5979} |
| `chromeGpuPssKb` | {'int': 5979} |
| `chromeOtherPssKb` | {'int': 5979} |
| `chromeProcesses` | {'int': 5979} |
| `chromeProfiles` | {'int': 5979} |
| `chromeRendererMaxPssKb` | {'int': 5979} |
| `chromeRendererPssKb` | {'int': 5979} |
| `chromeRenderers` | {'int': 5979} |
| `chromeTabs` | {'int': 5979} |
| `chromeTabsProbedProfiles` | {'int': 5979} |
| `chromeUtilityPssKb` | {'int': 5979} |
| `desktopPssKb` | {'int': 5979} |
| `hostPssKb` | {'int': 5979} |
| `kind` | {'str': 5979} |
| `memAvailableKb` | {'int': 5979} |
| `memTotalKb` | {'int': 5979} |
| `otherPssKb` | {'int': 5979} |
| `processes` | {'int': 5979} |
| `pssFallbackProcesses` | {'int': 5979} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5979} |
| `boundedLogPssKb` | {'int': 5979} |
| `boxNodeOtherPssKb` | {'int': 5979} |
| `cookiePersistPssKb` | {'int': 5979} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5979} |
| `execDaemonWindowProcesses` | {'int': 5979} |
| `execDaemonWindowPssKb` | {'int': 5979} |
| `kind` | {'str': 5979} |
| `playwrightServerPssKb` | {'int': 5979} |
| `playwrightWorkerPssKb` | {'int': 5979} |
| `sandHostPssKb` | {'int': 5979} |
| `sessionSyncPssKb` | {'int': 5979} |
| `supervisorPssKb` | {'int': 5979} |
| `uaGovernorPssKb` | {'int': 5979} |
| `unrecognizedNodeProcesses` | {'int': 5979} |
| `unrecognizedNodePssKb` | {'int': 5979} |
| `webBotAuthPssKb` | {'int': 5979} |
| `windowRouterPssKb` | {'int': 5979} |
| `xfcePanelPssKb` | {'int': 5979} |
| `xvfbPssKb` | {'int': 5979} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1336} |
| `kind` | {'str': 1336} |
| `source` | {'str': 1336} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5979 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
