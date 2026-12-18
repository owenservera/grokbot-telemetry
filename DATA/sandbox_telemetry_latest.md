# sandbox_telemetry_parse — 2026-12-18 19:15:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6071175 lines=13177
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5921 |
| `process_role_sample` | 5921 |
| `store_fuse_start` | 1325 |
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
| `chromeBrowserPssKb` | {'int': 5921} |
| `chromeGpuPssKb` | {'int': 5921} |
| `chromeOtherPssKb` | {'int': 5921} |
| `chromeProcesses` | {'int': 5921} |
| `chromeProfiles` | {'int': 5921} |
| `chromeRendererMaxPssKb` | {'int': 5921} |
| `chromeRendererPssKb` | {'int': 5921} |
| `chromeRenderers` | {'int': 5921} |
| `chromeTabs` | {'int': 5921} |
| `chromeTabsProbedProfiles` | {'int': 5921} |
| `chromeUtilityPssKb` | {'int': 5921} |
| `desktopPssKb` | {'int': 5921} |
| `hostPssKb` | {'int': 5921} |
| `kind` | {'str': 5921} |
| `memAvailableKb` | {'int': 5921} |
| `memTotalKb` | {'int': 5921} |
| `otherPssKb` | {'int': 5921} |
| `processes` | {'int': 5921} |
| `pssFallbackProcesses` | {'int': 5921} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5921} |
| `boundedLogPssKb` | {'int': 5921} |
| `boxNodeOtherPssKb` | {'int': 5921} |
| `cookiePersistPssKb` | {'int': 5921} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5921} |
| `execDaemonWindowProcesses` | {'int': 5921} |
| `execDaemonWindowPssKb` | {'int': 5921} |
| `kind` | {'str': 5921} |
| `playwrightServerPssKb` | {'int': 5921} |
| `playwrightWorkerPssKb` | {'int': 5921} |
| `sandHostPssKb` | {'int': 5921} |
| `sessionSyncPssKb` | {'int': 5921} |
| `supervisorPssKb` | {'int': 5921} |
| `uaGovernorPssKb` | {'int': 5921} |
| `unrecognizedNodeProcesses` | {'int': 5921} |
| `unrecognizedNodePssKb` | {'int': 5921} |
| `webBotAuthPssKb` | {'int': 5921} |
| `windowRouterPssKb` | {'int': 5921} |
| `xfcePanelPssKb` | {'int': 5921} |
| `xvfbPssKb` | {'int': 5921} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1325} |
| `kind` | {'str': 1325} |
| `source` | {'str': 1325} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5921 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
