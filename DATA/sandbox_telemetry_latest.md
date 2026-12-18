# sandbox_telemetry_parse — 2026-12-18 10:25:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5712188 lines=12387
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5571 |
| `process_role_sample` | 5571 |
| `store_fuse_start` | 1235 |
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
| `chromeBrowserPssKb` | {'int': 5571} |
| `chromeGpuPssKb` | {'int': 5571} |
| `chromeOtherPssKb` | {'int': 5571} |
| `chromeProcesses` | {'int': 5571} |
| `chromeProfiles` | {'int': 5571} |
| `chromeRendererMaxPssKb` | {'int': 5571} |
| `chromeRendererPssKb` | {'int': 5571} |
| `chromeRenderers` | {'int': 5571} |
| `chromeTabs` | {'int': 5571} |
| `chromeTabsProbedProfiles` | {'int': 5571} |
| `chromeUtilityPssKb` | {'int': 5571} |
| `desktopPssKb` | {'int': 5571} |
| `hostPssKb` | {'int': 5571} |
| `kind` | {'str': 5571} |
| `memAvailableKb` | {'int': 5571} |
| `memTotalKb` | {'int': 5571} |
| `otherPssKb` | {'int': 5571} |
| `processes` | {'int': 5571} |
| `pssFallbackProcesses` | {'int': 5571} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5571} |
| `boundedLogPssKb` | {'int': 5571} |
| `boxNodeOtherPssKb` | {'int': 5571} |
| `cookiePersistPssKb` | {'int': 5571} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5571} |
| `execDaemonWindowProcesses` | {'int': 5571} |
| `execDaemonWindowPssKb` | {'int': 5571} |
| `kind` | {'str': 5571} |
| `playwrightServerPssKb` | {'int': 5571} |
| `playwrightWorkerPssKb` | {'int': 5571} |
| `sandHostPssKb` | {'int': 5571} |
| `sessionSyncPssKb` | {'int': 5571} |
| `supervisorPssKb` | {'int': 5571} |
| `uaGovernorPssKb` | {'int': 5571} |
| `unrecognizedNodeProcesses` | {'int': 5571} |
| `unrecognizedNodePssKb` | {'int': 5571} |
| `webBotAuthPssKb` | {'int': 5571} |
| `windowRouterPssKb` | {'int': 5571} |
| `xfcePanelPssKb` | {'int': 5571} |
| `xvfbPssKb` | {'int': 5571} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1235} |
| `kind` | {'str': 1235} |
| `source` | {'str': 1235} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5571 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
