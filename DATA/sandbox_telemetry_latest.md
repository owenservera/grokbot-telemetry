# sandbox_telemetry_parse — 2026-12-22 13:08:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7581279 lines=16446
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7397 |
| `process_role_sample` | 7397 |
| `store_fuse_start` | 1640 |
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
| `chromeBrowserPssKb` | {'int': 7397} |
| `chromeGpuPssKb` | {'int': 7397} |
| `chromeOtherPssKb` | {'int': 7397} |
| `chromeProcesses` | {'int': 7397} |
| `chromeProfiles` | {'int': 7397} |
| `chromeRendererMaxPssKb` | {'int': 7397} |
| `chromeRendererPssKb` | {'int': 7397} |
| `chromeRenderers` | {'int': 7397} |
| `chromeTabs` | {'int': 7397} |
| `chromeTabsProbedProfiles` | {'int': 7397} |
| `chromeUtilityPssKb` | {'int': 7397} |
| `desktopPssKb` | {'int': 7397} |
| `hostPssKb` | {'int': 7397} |
| `kind` | {'str': 7397} |
| `memAvailableKb` | {'int': 7397} |
| `memTotalKb` | {'int': 7397} |
| `otherPssKb` | {'int': 7397} |
| `processes` | {'int': 7397} |
| `pssFallbackProcesses` | {'int': 7397} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7397} |
| `boundedLogPssKb` | {'int': 7397} |
| `boxNodeOtherPssKb` | {'int': 7397} |
| `cookiePersistPssKb` | {'int': 7397} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7397} |
| `execDaemonWindowProcesses` | {'int': 7397} |
| `execDaemonWindowPssKb` | {'int': 7397} |
| `kind` | {'str': 7397} |
| `playwrightServerPssKb` | {'int': 7397} |
| `playwrightWorkerPssKb` | {'int': 7397} |
| `sandHostPssKb` | {'int': 7397} |
| `sessionSyncPssKb` | {'int': 7397} |
| `supervisorPssKb` | {'int': 7397} |
| `uaGovernorPssKb` | {'int': 7397} |
| `unrecognizedNodeProcesses` | {'int': 7397} |
| `unrecognizedNodePssKb` | {'int': 7397} |
| `webBotAuthPssKb` | {'int': 7397} |
| `windowRouterPssKb` | {'int': 7397} |
| `xfcePanelPssKb` | {'int': 7397} |
| `xvfbPssKb` | {'int': 7397} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1640} |
| `kind` | {'str': 1640} |
| `source` | {'str': 1640} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7397 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
